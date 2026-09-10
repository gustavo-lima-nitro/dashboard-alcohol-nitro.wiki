# Desempenho

_Area: qualidade · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Onde estão os custos e por que o app é rápido apesar de recalcular tudo por tela.

## Sumário

- [Cold start e carregamento](#cold-start-e-carregamento)
- [Custo de recomposição](#custo-de-recomposição)
- [Uso de remember](#uso-de-remember)
- [Custo dos gráficos e do fundo](#custo-dos-gráficos-e-do-fundo)
- [Custo de cada cálculo estatístico](#custo-de-cada-cálculo-estatístico)
- [Oportunidades](#oportunidades)

## Cold start e carregamento

- A base (193 linhas, ~7 KB) é lida **uma vez** no `init` do `ViewModel`, em
  `Dispatchers.IO` (`DashboardViewModel.kt:56`), então o *parsing* não bloqueia a
  UI. Enquanto isso, `NitroLoading` é exibido.
- Cold start medido em ~2,5 s no emulador da validação 1.0.0 (Pixel 6, Android 14)
  — ver [estratégia de testes](App-Qualidade-Estrategia-de-Testes).

## Custo de recomposição

O estado é um único `StateFlow`. Cada emissão (trocar métrica, alternar
continente) faz as telas ativas recomporem. Como só há uma tela visível por vez
(navegação por gaveta), o escopo de recomposição é pequeno.

> **Nota**
> Trocar a métrica recalcula as estatísticas da tela ativa. Para 193 linhas isso
> é imperceptível. O que **poderia** custar é recomputar dentro do corpo do
> composable sem memoização — ver [uso de remember](#uso-de-remember).

## Uso de remember

Boas práticas já presentes:

- `RankingScreen` memoiza a lista ordenada com `remember(state.filtered, metric, descending, take)`
  (`RankingScreen.kt:40`).
- `ContinentsScreen` memoiza os perfis (`ContinentsScreen.kt:65`).
- `CorrelationScreen` memoiza `matrix` e `pairs` (`CorrelationScreen.kt:46`).
- `ScatterScreen`, `DistributionScreen`, `InsightsScreen`, `DataScreen` memoizam
  seus derivados.

> **Atenção**
> `OverviewScreen` **não** memoiza: `Stats.summarize` e as médias por tipo são
> chamadas direto no corpo do composable (`OverviewScreen.kt:43`, `:155`). Isso
> recalcula a cada recomposição da tela. Para 193 linhas é barato e não causa jank
> percebido, mas é a inconsistência mais visível de memoização — registrada em
> [estado](App-Meta-Estado-da-Documentacao).

## Custo dos gráficos e do fundo

- `NitroBackground` (`components/Background.kt:28`) desenha três halos radiais + a
  malha a cada frame, com uma animação infinita de 24 s. É desenho em `Canvas`,
  barato, mas é a única animação **sempre ativa** — roda mesmo com a tela parada.
- Demais animações são disparadas por entrada (Panels, barras, histograma,
  dispersão) e terminam; não custam em regime.
- O `OrbitAccent` (`NitroDrawer.kt:357`) roda em 18 s, mas só quando montado.

## Custo de cada cálculo estatístico

Para `n ≤ 193`:

| Cálculo | Complexidade | Nota |
|---|---|---|
| `summarize` | `O(n log n)` | Ordena para quantis |
| `pearson` / `linearFit` | `O(n)` por par | Um passo sobre os pares |
| Matriz de correlação | 16 × `pearson` | `CorrelationScreen`; memoizada |
| `histogram` | `O(n)` | + `log10(n)` para `k` |
| Insights | soma dos acima | Recalcula grupos por continente |

Tudo linear ou quase-linear em `n`; o gargalo teórico seria a matriz (16 chamadas)
mas ela é memoizada por `data`.

## Oportunidades

1. Memoizar os cálculos de `OverviewScreen` com `remember(state.filtered, metric)`.
2. Extrair as estatísticas por métrica/recorte para um cache no `ViewModel`,
   evitando recomputar as mesmas médias em telas diferentes.
3. Considerar pausar a animação do fundo quando o app está em segundo plano (o
   `rememberInfiniteTransition` já para fora de composição, mas o custo por frame
   em primeiro plano permanece).

Nenhuma é urgente: o app é fluido no alvo. São refinamentos, registrados em
[estado](App-Meta-Estado-da-Documentacao).

## Veja também

- [Estatística](App-Referencia-Estatistica)
- [Gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado)
- [Design system](App-Arquitetura-Design-System)
- [Estratégia de testes](App-Qualidade-Estrategia-de-Testes)
