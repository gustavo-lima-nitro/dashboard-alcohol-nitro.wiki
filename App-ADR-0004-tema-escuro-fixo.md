# ADR-0004 — Tema escuro fixo por marca

_Area: adr · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

## Contexto

O Android oferece tema claro/escuro conforme a preferência do sistema
(`isSystemInDarkTheme()`). A identidade Nitro, porém, é construída sobre o
azul-almirante (`#00121F`/`#003663`) com acentos citron e chartreuse. Uma variante
clara descaracterizaria a marca e exigiria uma segunda paleta completa.

## Decisão

Aplicar um `darkColorScheme` fixo em `NitroTheme`
(`app/src/main/java/br/com/nitro/alcoholintel/ui/theme/Theme.kt:35`) e **ignorar**
`isSystemInDarkTheme()` de propósito — ele é chamado apenas para não disparar
aviso de parâmetro não usado (`Theme.kt:37`). O `windowBackground` do tema XML
também é fixado em `@color/navy_900` (`res/values/themes.xml`).

## Alternativas consideradas

- **Seguir o tema do sistema** — rejeitada: quebra a identidade da marca no modo
  claro.
- **Oferecer dois temas de marca** — rejeitada: dobra o custo de design e teste
  sem demanda; o dashboard web também é escuro-único.

## Consequências

- Uma única paleta a manter e testar.
- Contraste precisa ser garantido só no fundo escuro — ver
  [acessibilidade](App-Qualidade-Acessibilidade).
- `MainActivity` liga edge-to-edge com o fundo escuro correndo atrás das barras
  do sistema (`MainActivity.kt:13`), coerente com o tema único.

## Status

Aceito.

## Data

2026-09-10 (documentado; decisão vigente desde a versão 1.0.0).

## Veja também

- [Design system](App-Arquitetura-Design-System)
- [Acessibilidade](App-Qualidade-Acessibilidade)
- [Índice de ADRs](App-ADRs)
