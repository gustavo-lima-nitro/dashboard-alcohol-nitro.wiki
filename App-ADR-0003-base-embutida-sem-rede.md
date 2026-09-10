# ADR-0003 — Base embutida em assets, sem rede

_Area: adr · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

## Contexto

O app precisa de uma base de 193 países. Ela é pequena (~7 KB), estável e não
contém dado pessoal. Buscá-la pela rede introduziria dependência de conectividade,
uma superfície de ataque, latência no *cold start* e questões de privacidade
(qualquer requisição vaza metadados do dispositivo).

## Decisão

Empacotar a base como `app/src/main/assets/drinks.csv` e lê-la uma vez no
`init` do `ViewModel`, em `Dispatchers.IO`
(`DrinksRepository.load`, `.../data/DrinksRepository.kt:16`). **Nenhuma chamada de
rede em nenhum ponto do app.** O `AndroidManifest.xml` não declara a permissão
`INTERNET`.

## Alternativas consideradas

- **Base via API** — rejeitada: quebra o modo offline, adiciona permissão de
  rede e superfície de risco, sem ganho para dado estático.
- **Base em banco local (Room/SQLite)** — rejeitada: excessivo para 193 linhas
  lidas uma vez; um CSV em assets é mais simples e versionável.

## Consequências

- Modo offline garantido; funciona em modo avião.
- Atualizar a base é publicar uma nova versão do app (trocar o CSV) — aceitável
  para a cadência do dado.
- A garantia "nenhum dado sai do aparelho" é verificável pela ausência da
  permissão `INTERNET` — ver
  [segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade).

> **Importante**
> Se um dia o app precisar de rede, esta ADR deve ser marcada como *Substituída*,
> a permissão adicionada de forma explícita e a página de segurança revista na
> mesma mudança.

## Status

Aceito.

## Data

2026-09-10 (documentado; decisão vigente desde a versão 1.0.0).

## Veja também

- [Camada de dados](App-Arquitetura-Camada-de-Dados)
- [Segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade)
- [Dicionário de dados](App-Dados-Dicionario-de-Dados)
- [Índice de ADRs](App-ADRs)
