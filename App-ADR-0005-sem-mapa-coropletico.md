# ADR-0005 — Sem mapa coroplético; perfil por continente

_Area: adr · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

## Contexto

O painel web embute um atlas TopoJSON de ~100 KB decodificado à mão e renderiza um
mapa-múndi coroplético. Em uma tela de telefone, um mapa-múndi rende pouco: países
pequenos somem, o toque é impreciso e o atlas pesaria no APK.

## Decisão

Não portar o mapa. O recorte geográfico é entregue como **perfil por continente**
na tela `continents` (`.../ui/screens/ContinentsScreen.kt:61`): média por
continente, composição do mix cerveja/destilados/vinho e, por continente,
dispersão, amplitude e líder.

## Alternativas consideradas

- **Portar o coroplético** — rejeitada: peso do atlas e baixa legibilidade em
  telefone.
- **Mapa simplificado (bolhas por país)** — rejeitada: ainda impreciso ao toque e
  redundante com o Ranking.

## Consequências

- O app não carrega o atlas TopoJSON; APK menor.
- A leitura geográfica fica agregada por região, o que casa melhor com a largura
  do telefone.
- A rampa de cor do coroplético (`Ramp`, `theme/Color.kt:35`) e `rampColor`
  (`components/Charts.kt:504`) permanecem no código, disponíveis, mas hoje **não
  são usadas por nenhuma tela** — dívida menor registrada em
  [estado](App-Meta-Estado-da-Documentacao).

## Status

Aceito.

## Data

2026-09-10 (documentado; decisão vigente desde a versão 1.0.0).

## Veja também

- [Paridade com o site](App-Paridade-com-o-Site)
- [Referência de telas — Perfil por continente](App-Referencia-Telas#perfil-por-continente)
- [Índice de ADRs](App-ADRs)
