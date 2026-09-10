# Modelos e tipos

_Area: referencia · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Data classes e enums do domínio. Base:
`app/src/main/java/br/com/nitro/alcoholintel/`.

## Sumário

- [Diagrama de classes](#diagrama-de-classes)
- [Country](#country)
- [Metric](#metric)
- [Continent](#continent)
- [Summary](#summary)
- [Bin](#bin)
- [DashboardState](#dashboardstate)

## Diagrama de classes

```mermaid
classDiagram
    class Country {
        +String name
        +Double? beer
        +Double? spirit
        +Double? wine
        +Double? total
        +Continent continent
        +value(Metric) Double?
    }
    class Metric {
        <<enum>>
        TOTAL BEER SPIRIT WINE
        +String key label short unit
        +Int dec
        +Color color
    }
    class Continent {
        <<enum>>
        AFRICA ASIA EUROPE
        NORTH_AMERICA SOUTH_AMERICA
        OCEANIA UNMAPPED
        +String en pt
        +Color color
    }
    class Summary {
        +Int n
        +Double sum
        +Double? mean median sd min max q1 q3
        +cv Double?
    }
    class DashboardState {
        +Boolean loading
        +List~Country~ all
        +Metric metric
        +Set~Continent~ selectedContinents
        +availableContinents List~Continent~
        +filtered List~Country~
    }
    Country --> Continent
    Country ..> Metric : value(m)
    DashboardState --> Country
    DashboardState --> Metric
    DashboardState --> Continent
```

## Country

`data/Country.kt:7` — uma linha da base. Valores anuláveis porque a base admite
`NA`; nulo nunca é tratado como zero.

```kotlin
data class Country(
    val name: String,
    val beer: Double?,
    val spirit: Double?,
    val wine: Double?,
    val total: Double?,
    val continent: Continent,
) {
    fun value(metric: Metric): Double? = when (metric) {
        Metric.TOTAL -> total
        Metric.BEER -> beer
        Metric.SPIRIT -> spirit
        Metric.WINE -> wine
    }
}
```

`value(metric)` (`Country.kt:15`) é o ponto único que traduz uma `Metric` no
campo correspondente — usado por praticamente toda tela.

## Metric

`data/Metrics.kt:13` — registro único das métricas (ver
[ADR-0001](App-ADR-0001-registro-unico-de-metricas)).

| Constante | `key` | `label` | `unit` | `dec` | `color` |
|---|---|---|---|---|---|
| `TOTAL` | `total` | Total | `L` | 1 | `Citron` |
| `BEER` | `beer` | Cerveja | `doses` | 0 | `Citron` |
| `SPIRIT` | `spirit` | Destilados | `doses` | 0 | `Chartreuse` |
| `WINE` | `wine` | Vinho | `doses` | 0 | `WineBlue` |

- `short` — rótulo longo para metadados (ex.: "Total de álcool puro").
- `Metric.ordered` (`Metrics.kt:28`) — ordem canônica do controle segmentado.

## Continent

`data/Metrics.kt:33` — continentes na ordem canônica, com rótulo pt-BR e cor.

| Constante | `en` | `pt` | Observação |
|---|---|---|---|
| `AFRICA` | Africa | África | |
| `ASIA` | Asia | Ásia | |
| `EUROPE` | Europe | Europa | |
| `NORTH_AMERICA` | North America | América do Norte | |
| `SOUTH_AMERICA` | South America | América do Sul | |
| `OCEANIA` | Oceania | Oceania | |
| `UNMAPPED` | — | Sem mapeamento | Só aparece quando povoado |

- `Continent.real` (`Metrics.kt:44`) — os seis reais, sem `UNMAPPED`.
- `Continent.fromEn(en)` (`Metrics.kt:46`) — resolve pelo nome inglês; desconhecido
  cai em `UNMAPPED`. O de-para por nome de país está em
  [Gazetteer](App-Arquitetura-Camada-de-Dados#de-para-de-continente).

## Summary

`data/Stats.kt:11` — resumo descritivo de uma série. `n == 0` é estado legítimo
(filtro vazio): todos os campos ficam nulos.

| Campo | Tipo | Nulo quando |
|---|---|---|
| `n` | `Int` | nunca (0 se vazio) |
| `sum` | `Double` | nunca (0.0 se vazio) |
| `mean`, `median`, `sd`, `min`, `max`, `q1`, `q3` | `Double?` | série vazia |
| `cv` | `Double?` (get) | média nula ou zero |

`cv` (`Stats.kt:23`) = `sd / mean * 100`, nulo quando a média é zero. Detalhe dos
cálculos em [estatística](App-Referencia-Estatistica).

## Bin

`data/Stats.kt:129` — uma classe do histograma: `from`, `to`, `count`. Produzida
por `Stats.histogram` (ver [estatística](App-Referencia-Estatistica#histograma-por-sturges)).

## DashboardState

`DashboardViewModel.kt:23` — estado global imutável. Documentado em detalhe em
[gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado); os campos
derivados `availableContinents` e `filtered` são `val` computados, não
armazenados.

## Veja também

- [Camada de dados](App-Arquitetura-Camada-de-Dados)
- [Estatística](App-Referencia-Estatistica)
- [Gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado)
- [Índice de símbolos](App-Referencia-Indice-de-Simbolos)
