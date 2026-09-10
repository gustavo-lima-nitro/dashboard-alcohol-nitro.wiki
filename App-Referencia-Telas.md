# Referência de telas

_Area: referencia · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Uma seção por tela, com o **contrato**: o que lê do estado, o que mantém local, o
que renderiza e como trata o recorte vazio. Todas as telas assinam
`fun XScreen(viewModel: DashboardViewModel)` e são embrulhadas por `ScreenShell`
(`ui/screens/ScreenShell.kt:22`), que dá rolagem vertical e respiro lateral. Base:
`app/src/main/java/br/com/nitro/alcoholintel/ui/screens/`.

## Sumário

- [Visão geral](#visão-geral)
- [Ranking](#ranking)
- [Perfil por continente](#perfil-por-continente)
- [Distribuição](#distribuição)
- [Correlação](#correlação)
- [Dispersão & regressão](#dispersão--regressão)
- [Insights automáticos](#insights-automáticos)
- [Base filtrada](#base-filtrada)
- [Filtros](#filtros)

> **Nota**
> **Entrada comum:** todas leem `state` via `collectAsStateWithLifecycle()` e
> partem de `state.filtered` (o recorte). **Saída comum:** nenhuma; as telas
> mutam o estado global apenas por métodos do `ViewModel`
> (`setMetric`, `toggleContinent`, `setScatterX/Y`).

## Visão geral

`OverviewScreen` — rota `overview` — `OverviewScreen.kt:40`.

| Contrato | |
|---|---|
| Lê do estado | `filtered`, `metric`, `all` (contagem) |
| Estado local | nenhum |
| Muta | `setMetric` (via `MetricSelector`) |
| Recorte vazio | `EmptyNote` em cada painel quando `summary.n == 0` |

Painéis:

1. **Destaque do recorte** — país líder na métrica ativa, seu continente, valor
   com `CountUpText` e razão "N× a média do recorte".
2. **Indicadores** — os sete KPIs em `StatCard`: soma, média, mediana, máximo,
   mínimo, desvio padrão e contagem de países. Metadados incluem IQR e sinal de
   assimetria.
3. **Divisão por tipo** — `DonutChart` das médias de cerveja/destilados/vinho,
   com legenda em doses e percentual.

## Ranking

`RankingScreen` — rota `ranking` — `RankingScreen.kt:32`.

| Contrato | |
|---|---|
| Lê do estado | `filtered`, `metric` |
| Estado local | `descending: Boolean`, `topIndex: Int` (TOP 10/20/50) |
| Muta | `setMetric` |
| Recorte vazio | `EmptyNote` quando a lista fica vazia |

Ordena `filtered` pela métrica (nulos fora), inverte se `descending`, corta em
`TOP_OPTIONS[topIndex]` (`RankingScreen.kt:25`, valores `10, 20, 50`) e renderiza
com `BarList`. Título alterna "Maiores/Menores consumos".

## Perfil por continente

`ContinentsScreen` — rota `continents` — `ContinentsScreen.kt:61`. Substitui o
mapa coroplético do web ([ADR-0005](App-ADR-0005-sem-mapa-coropletico)).

| Contrato | |
|---|---|
| Lê do estado | `filtered`, `metric` |
| Estado local | nenhum (perfis em `remember` derivado) |
| Muta | `setMetric` |
| Recorte vazio | `EmptyNote` quando não há perfis |

Monta um `ContinentProfile` privado (`ContinentsScreen.kt:46`) por continente
presente, com `summary` e médias por tipo. Painéis: **Média por continente**
(`BarList`), **Composição do mix** (`StackedBar` por continente) e um painel por
continente com média, mediana, desvio, CV, amplitude e líder.

## Distribuição

`DistributionScreen` — rota `distribution` — `DistributionScreen.kt:34`.

| Contrato | |
|---|---|
| Lê do estado | `filtered`, `metric` |
| Estado local | nenhum (`bins` em `remember`) |
| Muta | `setMetric` |
| Recorte vazio | `EmptyNote` quando `bins` vazio / `n == 0` |

Painéis: **Histograma** (classes por Sturges, ver
[estatística](App-Referencia-Estatistica#histograma-por-sturges)), **Posição e dispersão**
(mín, quartis, mediana, máx, média, desvio, CV, com leitura textual de
assimetria) e **Classes em detalhe** (contagem por faixa com `IntensityBar`).

## Correlação

`CorrelationScreen` — rota `correlation` — `CorrelationScreen.kt:41`.

| Contrato | |
|---|---|
| Lê do estado | `filtered` |
| Estado local | nenhum (`matrix` e `pairs` em `remember`) |
| Muta | nada (sem `MetricSelector` — correlaciona todos os tipos) |
| Recorte vazio | `EmptyNote` "mínimo 3 países" quando `data.size < 3` |

Calcula a matriz 4×4 de Pearson entre `Metric.ordered` e a renderiza com
`CorrelationMatrix` + legenda de rampa. Painel **Pares** lista `r` e `R²`
ordenados por `|r|`; pares com o total ganham a nota "o total agrega os três
tipos". Painel **Leitura** destaca o par mais forte e o mais independente
**entre tipos** (exclui o total, para não reportar tautologia — ver
[estatística](App-Referencia-Estatistica#pearson)).

## Dispersão & regressão

`ScatterScreen` — rota `scatter` — `ScatterScreen.kt:41`. Anotada
`@OptIn(ExperimentalLayoutApi::class)` por causa do `FlowRow` da legenda.

| Contrato | |
|---|---|
| Lê do estado | `filtered`, `scatterX`, `scatterY` |
| Estado local | nenhum (`points`, `fit`, `r` em `remember`) |
| Muta | `setScatterX`, `setScatterY` (via `MiniSelector`) |
| Recorte vazio | `EmptyNote` "menos de 3 pares" / "sem variação em X" |

Painéis: **Eixos** (dois `MiniSelector` de tipo), **X × Y** (`ScatterPlot` com
pontos coloridos por continente e a reta), **Ajuste** (equação, `r`, `R²`, força)
e **Legenda** (cor por continente com contagem).

## Insights automáticos

`InsightsScreen` — rota `insights` — `InsightsScreen.kt:46`.

| Contrato | |
|---|---|
| Lê do estado | `filtered`, `metric` |
| Estado local | nenhum (`insights` em `remember`) |
| Muta | `setMetric` |
| Recorte vazio | `EmptyNote` quando não há leituras |

`buildInsights(data, metric)` (`InsightsScreen.kt:101`) gera **no máximo seis**
leituras, na ordem do dashboard, e **nenhum texto é fixo** — se o recorte não
sustentar uma leitura, ela não aparece:

1. País líder e sua razão à média.
2. Continente de maior média × o de menor (só com ≥ 3 países por grupo).
3. Par de tipos mais correlacionado (inclui total).
4. Par mais independente (exclui total).
5. Desvio/média + leitura de assimetria contra a mediana.
6. Contagem de países com consumo zero na métrica.

## Base filtrada

`DataScreen` — rota `data` — `DataScreen.kt:61`.

| Contrato | |
|---|---|
| Lê do estado | `filtered`, `all` (contagem) |
| Estado local | `query: String`, `sortIndex: Int`, `expanded: String?` |
| Muta | nada |
| Recorte vazio | `EmptyNote`; se houver busca sem resultado, "Nenhum país corresponde a …" |

Busca por nome usando `Gazetteer.norm` (`DataScreen.kt:71`), então "Sao" encontra
"São". Ordena por País ou por qualquer métrica, com **nulos sempre ao fim**
(`DataScreen.kt:79`). Tocar um país expande a linha com os quatro valores e um
`StackedBar` do mix.

## Filtros

`FiltersScreen` — rota `filters` — `FiltersScreen.kt:29`. O único ponto onde o
recorte global é editado.

| Contrato | |
|---|---|
| Lê do estado | `metric`, `selectedContinents`, `availableContinents`, `filtered`, `all` |
| Estado local | nenhum |
| Muta | `setMetric`, `toggleContinent`, `selectAllContinents` |
| Recorte vazio | Estado válido; a própria tela avisa que "todos os painéis mostram recorte vazio" |

Painéis: **Tipo de bebida** (`MetricSelector`), **Continentes**
(`ContinentFilter`, com aviso quando vazio) e **Recorte atual** (base completa, no
recorte, com valor, média e contagem de "Sem mapeamento" de continente).

## Veja também

- [Componentes](App-Referencia-Componentes)
- [Navegação](App-Arquitetura-Navegacao)
- [Gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado)
- [Estatística](App-Referencia-Estatistica)
- [Qualidade e validação](App-Dados-Qualidade-e-Validacao)
