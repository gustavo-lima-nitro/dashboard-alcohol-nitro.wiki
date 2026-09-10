# ADR-0006 — Compose puro, sem injeção de dependências

_Area: adr · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

## Contexto

Frameworks de DI (Hilt, Koin) e camadas de repositório injetável são comuns em
apps Android. Para um app de leitura única, sem back-end, com uma fonte de dados
(o CSV embutido) e um `ViewModel`, essa infraestrutura adicionaria peso e
cerimônia sem benefício claro.

## Decisão

Construir o app com **Compose puro**, sem DI. As dependências de dados são
`object`s sem estado, alcançados diretamente:

- `DrinksRepository` (`object`, `.../data/DrinksRepository.kt:12`)
- `Stats` (`object`, `.../data/Stats.kt:26`)
- `Gazetteer` (`object`, `.../data/Gazetteer.kt:12`)

O `DashboardViewModel` é obtido por `viewModel()` do Compose
(`.../ui/NitroApp.kt:66`). Nenhum grafo de injeção, nenhum módulo de DI.

## Alternativas consideradas

- **Hilt** — rejeitada: excesso de infraestrutura para uma dependência de dados
  estática.
- **Repositório com interface + implementação** — rejeitada por ora: não há
  segunda implementação nem necessidade de *mock* em produção; a testabilidade é
  preservada porque `DrinksRepository.parse(text)` é uma função pura testável sem
  Android (ver [estratégia de testes](App-Qualidade-Estrategia-de-Testes)).

## Consequências

- Menos código e menos dependências; *build* mais simples.
- `object`s são *singletons* de processo — aceitável porque são sem estado.
- Se surgir uma segunda fonte de dados ou necessidade de trocar implementação em
  teste, esta decisão deve ser revista (extrair interface e injetar).

## Status

Aceito.

## Data

2026-09-10 (documentado; decisão vigente desde a versão 1.0.0).

## Veja também

- [Visão geral de arquitetura](App-Arquitetura-Visao-Geral)
- [Estratégia de testes](App-Qualidade-Estrategia-de-Testes)
- [Índice de ADRs](App-ADRs)
