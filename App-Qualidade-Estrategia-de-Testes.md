# Estratégia de testes

_Area: qualidade · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

O estado atual dos testes e o que seria natural cobrir. Honestamente: **hoje não
há suíte de testes automatizados** no projeto; a validação da versão 1.0.0 foi
manual, em emulador.

## Sumário

- [Estado atual](#estado-atual)
- [O que é testável sem Android](#o-que-é-testável-sem-android)
- [O que precisa de instrumentação](#o-que-precisa-de-instrumentação)
- [Previews de Compose](#previews-de-compose)
- [Validação manual da 1.0.0](#validação-manual-da-100)

## Estado atual

| Tipo | Existe? | Observação |
|---|---|---|
| Testes de unidade (`test/`) | Não | Nenhum diretório `src/test` no módulo |
| Testes instrumentados (`androidTest/`) | Não | — |
| Previews de Compose | Não (explícitos) | Nenhum `@Preview` definido |
| Validação manual | Sim | Registrada no `README.md` (ver abaixo) |

> **Atenção**
> A ausência de testes é a maior lacuna de qualidade do projeto. O parser
> tolerante e as estatísticas são exatamente o tipo de código que se beneficia de
> testes de unidade — funções puras, muitos casos-limite. Registrado como backlog
> em [estado](App-Meta-Estado-da-Documentacao).

## O que é testável sem Android

Estas funções são puras e não dependem do framework — ideais para
`src/test/` (JUnit puro):

- `DrinksRepository.parse(text)` (`data/DrinksRepository.kt:21`) — delimitadores,
  BOM, aspas com escape, convenções decimais, `NA`→nulo, `total` casado por
  último, total derivado.
- `Stats.*` (`data/Stats.kt`) — média, quantis por interpolação, desvio amostral,
  Pearson (< 3 pares, lado constante), `linearFit`, `histogram` (Sturges e faixa
  `[5,14]`, última classe fechada à direita), `strength` (faixas contíguas).
- `Gazetteer.norm` e `continentOf` (`data/Gazetteer.kt`) — normalização e grafias
  alternativas; país desconhecido → `UNMAPPED`.
- `fmt`/`fmtCompact`/`fmtR`/`pct` (`ui/components/Format.kt`, `Charts.kt:611`).

> **Dica**
> Casos de regressão de alto valor: `strength(0.194)` deve ser "desprezível" (não
> "muito forte"); um cabeçalho com `beer_servings` **não** pode ser casado como
> `total`; `NA` nunca vira `0.0`.

## O que precisa de instrumentação

- Fluxo do `DashboardViewModel` (carregamento em `Dispatchers.IO`, "tudo
  selecionado por padrão", recorte vazio).
- Navegação pela gaveta e a regra de pilha (`popUpTo` + `launchSingleTop`).
- Comportamento das telas com recorte vazio.

## Previews de Compose

O projeto **não** define `@Preview` hoje, embora dependa de
`androidx.ui.tooling.preview` e `ui-tooling` (debug). Adicionar previews dos
componentes (`Panel`, `StatCard`, `BarList`, `Histogram`, `DonutChart`,
`CorrelationMatrix`) daria retorno rápido de UI sem emulador. Backlog em
[estado](App-Meta-Estado-da-Documentacao).

## Validação manual da 1.0.0

Registrada no `README.md` do projeto: emulador headless (Pixel 6, Android 14,
`google_apis` x86_64). Cobertura: instalação, cold start ~2,5 s, navegação pelas
nove telas e o caminho de recorte vazio. Sem crash e sem exceção nos buffers
`crash`/`main` do logcat; números conferidos contra a base (máximo 14,4 L, média
4,72, mediana 4,20, `n = 193`; histograma soma 193).

## Veja também

- [Estatística](App-Referencia-Estatistica)
- [Qualidade e validação](App-Dados-Qualidade-e-Validacao)
- [Camada de dados](App-Arquitetura-Camada-de-Dados)
- [Desempenho](App-Qualidade-Desempenho)
