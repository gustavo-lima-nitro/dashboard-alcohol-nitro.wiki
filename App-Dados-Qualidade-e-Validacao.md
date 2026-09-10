# Qualidade e validação

_Area: dados · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Como o app se comporta nos casos degenerados. A filosofia é a do dashboard: **um
estado-limite avisa, não quebra**.

## Sumário

- [Casos degenerados e resposta](#casos-degenerados-e-resposta)
- [Recorte vazio](#recorte-vazio)
- [Nulo versus zero](#nulo-versus-zero)
- [Constância e amostra pequena](#constância-e-amostra-pequena)
- [País sem mapeamento](#país-sem-mapeamento)
- [Robustez de parsing](#robustez-de-parsing)

## Casos degenerados e resposta

| Caso | Onde é detectado | Resposta |
|---|---|---|
| Recorte vazio (`filtered` vazio) | cada tela, `summary.n == 0` | `EmptyNote("Sem dados no filtro atual.")` |
| Busca sem resultado | `DataScreen` | "Nenhum país corresponde a …" |
| `< 3` países para correlação | `CorrelationScreen.kt:67` | `EmptyNote("mínimo 3 países")` |
| `< 3` pares completos na dispersão | `ScatterScreen.kt:84` | `EmptyNote("menos de 3 pares…")` |
| X constante no ajuste | `Stats.linearFit` → `null` | `EmptyNote("sem variação em X…")` |
| Falha ao ler o CSV | `DashboardViewModel.init` | `state.error` → `ErrorState` |
| Métrica sem doses (donut) | `OverviewScreen`, `total <= 0` | `EmptyNote` |

## Recorte vazio

Desmarcar todos os continentes é **alcançável de propósito** e é um estado
legítimo (ver [ADR-0002](App-ADR-0002-estado-unico-global)).
`Stats.summarize` de uma lista vazia devolve `Summary(0, 0.0, null, …)`, e cada
painel checa `summary.n == 0` (ou o equivalente) antes de desenhar. A tela de
[Filtros](App-Referencia-Telas#filtros) chega a explicar isso ao usuário.

## Nulo versus zero

> **Importante**
> Um `NA` na base vira `null`, **nunca** zero (`toNum`,
> `data/DrinksRepository.kt:105`). A distinção é semântica: `null` é dado
> faltante; `0.0` é consumo nulo medido. Todas as estatísticas descartam nulos
> (`filterNotNull`), então um país sem dado de vinho não puxa a média de vinho
> para baixo — ele simplesmente não entra na conta.

A tela de [Insights](App-Referencia-Telas#insights-automáticos) conta países
com **consumo zero** (`value == 0.0`), o que é diferente de contar ausências.

## Constância e amostra pequena

- `Stats.pearson` e `Stats.linearFit` devolvem `null` com menos de 3 pares ou
  quando um lado é constante (denominador zero) — ver
  [estatística](App-Referencia-Estatistica#pearson).
- `Stats.summarize` com `n == 1` define `sd = 0.0` (não há dispersão a estimar).
- `Stats.histogram` com todos os valores iguais devolve uma única classe.

## País sem mapeamento

Nome de país que não casa no [Gazetteer](App-Arquitetura-Camada-de-Dados#de-para-de-continente)
cai em `Continent.UNMAPPED`. O bucket **é visível** e conta na tela de
[Filtros](App-Referencia-Telas#filtros) ("Sem mapeamento de continente: N").
Nunca há descarte silencioso de linha por causa do continente. A `Filters` conta
`unmapped` diretamente (`FiltersScreen.kt:79`).

> **Dica**
> Se `UNMAPPED` crescer entre versões da base, é sinal de que o `Gazetteer`
> precisa de uma grafia nova. É uma checagem barata de qualidade: abra a tela de
> Filtros e olhe a contagem "Sem mapeamento".

## Robustez de parsing

O parser tolera BOM, `\r\n`/`\r`/`\n`, delimitador variável (`, ; tab |`), aspas
com escape `""` e as duas convenções decimais (`1.234,5` e `1,234.5`). Linha sem
nome de país é descartada (`DrinksRepository.kt:33`). Detalhe em
[camada de dados](App-Arquitetura-Camada-de-Dados#o-parser-tolerante).

> **Atenção**
> Não há testes automatizados exercendo esses ramos hoje (ver
> [estratégia de testes](App-Qualidade-Estrategia-de-Testes)). A robustez é
> por construção, não por suíte. Um CSV malformado que passe pelo parser sem
> erro, mas com colunas trocadas, produziria números errados **silenciosamente** —
> risco registrado em [estado](App-Meta-Estado-da-Documentacao).

## Veja também

- [Dicionário de dados](App-Dados-Dicionario-de-Dados)
- [Camada de dados](App-Arquitetura-Camada-de-Dados)
- [Estatística](App-Referencia-Estatistica)
- [Estratégia de testes](App-Qualidade-Estrategia-de-Testes)
