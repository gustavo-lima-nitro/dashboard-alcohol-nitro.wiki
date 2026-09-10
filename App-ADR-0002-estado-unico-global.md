# ADR-0002 — Estado único global para métrica e continentes

_Area: adr · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

## Contexto

O painel web mantém um objeto de estado `S` global: trocar o tipo de bebida ou o
filtro de continente em qualquer ponto reflete em todos os insights. O app quebra
esses insights em telas separadas, mas a expectativa do usuário é a mesma —
escolher "Cerveja" na Visão geral deve valer no Ranking, na Distribuição etc.

## Decisão

Um único `DashboardViewModel` expõe um `StateFlow<DashboardState>`
(`app/src/main/java/br/com/nitro/alcoholintel/DashboardViewModel.kt:48`). Métrica
(`metric`), continentes (`selectedContinents`) e eixos da dispersão são **globais**
no estado. Escolhas puramente locais (ordenação e "TOP N" do ranking, busca e
coluna da base, linha expandida) ficam em `remember` dentro da tela.

O recorte vazio (`selectedContinents` vazio ⇒ `filtered` vazio) é estado
**legítimo**: cada painel mostra `EmptyNote` em vez de quebrar.

## Alternativas consideradas

- **Um ViewModel por tela** — rejeitada: exigiria sincronizar métrica/continentes
  entre eles, reintroduzindo o problema que o estado global resolve.
- **Estado içado sem ViewModel** — rejeitada: perderia o estado em mudanças de
  configuração e complicaria o carregamento assíncrono da base.

## Consequências

- Fonte de verdade única e fácil de raciocinar; telas são funções puras do
  estado.
- Todo painel precisa tratar o caso `n == 0` explicitamente — ver
  [qualidade e validação](App-Dados-Qualidade-e-Validacao).
- As estatísticas são recalculadas por tela a cada emissão de estado; o custo é
  aceitável para 193 linhas — ver [desempenho](App-Qualidade-Desempenho).

## Status

Aceito.

## Data

2026-09-10 (documentado; decisão vigente desde a versão 1.0.0).

## Veja também

- [Gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado)
- [Qualidade e validação](App-Dados-Qualidade-e-Validacao)
- [Índice de ADRs](App-ADRs)
