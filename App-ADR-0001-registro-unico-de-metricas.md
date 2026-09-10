# ADR-0001 — Registro único de métricas

_Area: adr · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

## Contexto

O app exibe quatro tipos de bebida (Total, Cerveja, Destilados, Vinho) em nove
telas. Cada tipo tem rótulo, unidade, número de casas decimais e uma cor de
série. Se cada tela decidisse esses atributos por conta própria, uma mudança
(novo tipo, nova cor) exigiria editar todas as telas, e divergências seriam
inevitáveis. O painel web já resolvia isso com um objeto `METRICS`.

## Decisão

Concentrar tudo em um único `enum class Metric`
(`app/src/main/java/br/com/nitro/alcoholintel/data/Metrics.kt:13`), com os campos
`key`, `label`, `short`, `unit`, `dec` e `color`. `Metric.ordered`
(`Metrics.kt:28`) define a ordem canônica do controle segmentado. Nenhuma tela
escolhe cor ou formatação por conta própria.

## Alternativas consideradas

- **Constantes espalhadas por tela** — rejeitada: garante divergência.
- **Arquivo de recursos (`strings.xml`/`colors.xml`)** — rejeitada para cor de
  série: as cores de dado precisam ser `Color` de Compose e coexistir com lógica
  (casas decimais, ordem), o que um enum expressa melhor.

## Consequências

- Acrescentar um tipo de bebida é uma mudança local em `Metrics.kt`.
- `Country.value(metric)` (`Country.kt:15`) e todos os seletores se apoiam no
  enum; adicionar um valor ao enum obriga a tratar o novo caso em `value`.
- A cor de série sai do enum, exceto vinho (`WineBlue`), que é uma cor fora da
  paleta institucional referenciada pelo enum.

## Status

Aceito.

## Data

2026-09-10 (documentado; decisão vigente desde a versão 1.0.0).

## Veja também

- [Design system](App-Arquitetura-Design-System)
- [Modelos e tipos](App-Referencia-Modelos-e-Tipos)
- [Índice de ADRs](App-ADRs)
