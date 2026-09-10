# Paridade com o site

_Area: visao-geral · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

O app é a contraparte Android do painel web `Dashboards/index.html` do projeto
irmão `Dashboards_alcohol`. Esta página registra **o que é igual** e **o que
difere** entre os dois.

> **Nota**
> O projeto irmão `../Dashboards_alcohol` é referência de **leitura apenas**.
> Esta documentação nunca escreve nada nele. As afirmações abaixo foram
> conferidas contra o código Kotlin do app; onde citam o web, baseiam-se nos
> comentários do próprio código do app, que apontam a origem de cada regra.

## Sumário

- [O que é idêntico por decisão](#o-que-é-idêntico-por-decisão)
- [O que difere por adaptação ao telefone](#o-que-difere-por-adaptação-ao-telefone)
- [Tabela de paridade tela a tela](#tabela-de-paridade-tela-a-tela)

## O que é idêntico por decisão

O app **não é uma releitura**, é a mesma leitura em outro formato. São mantidos
intencionalmente iguais:

- **Base de dados.** As mesmas 193 linhas. O CSV do app
  (`app/src/main/assets/drinks.csv`) espelha `Dados/drinks.csv` do web.
- **Estatísticas.** Média, mediana, quartis por interpolação, desvio amostral,
  Pearson, ajuste linear, classes por Sturges — ver
  [estatística](App-Referencia-Estatistica). O código cita o dashboard como
  origem de cada fórmula.
- **Registro de métricas.** `Metric.kt` "espelha `METRICS` do dashboard web":
  rótulo, unidade, casas decimais e cor de série saem de um único lugar.
- **De-para país→continente.** `Gazetteer.kt` é portado do `CONT_RAW` do
  dashboard, com a mesma normalização (`norm()`).
- **Identidade visual.** Tokens de cor, tipografia Poppins, curva de easing
  `cubic-bezier(.22,.61,.36,1)` — ver [design system](App-Arquitetura-Design-System).
- **Regra de UX "tudo selecionado por padrão".** O app é útil sem nenhum toque de
  configuração — ver [gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado).
- **Recorte vazio é estado legítimo.** Desmarcar todos os continentes mostra
  "Sem dados no filtro atual." em vez de quebrar.

## O que difere por adaptação ao telefone

| Aspecto | Web | App Android |
|---|---|---|
| Layout | Página única, insights lado a lado | Uma tela por insight, via gaveta |
| Navegação | Rolagem vertical | Menu hambúrguer + `NavHost` animado |
| Mapa | Coroplético com atlas TopoJSON (~100 KB) | **Ausente** — substituído por perfil por continente ([ADR-0005](App-ADR-0005-sem-mapa-coropletico)) |
| Histograma | Sem limite prático de classes | Classes por Sturges limitadas a `[5, 14]` para caber na largura do telefone |
| Correlação | Rótulos completos | Cabeçalho truncado em 4 caracteres na matriz |

## Tabela de paridade tela a tela

| Insight do painel web | Tela do app | Rota |
|---|---|---|
| KPIs + destaque + divisão por tipo | Visão geral | `overview` |
| Ranking de países | Ranking | `ranking` |
| Perfil por continente (+ substitui o mapa) | Perfil por continente | `continents` |
| Histograma e quartis | Distribuição | `distribution` |
| Matriz de correlação | Correlação | `correlation` |
| Dispersão e regressão | Dispersão & regressão | `scatter` |
| Insights automáticos | Insights automáticos | `insights` |
| Tabela da base | Base filtrada | `data` |
| Controles de recorte | Filtros | `filters` |

O contrato de cada tela está em [referência de telas](App-Referencia-Telas).

## Veja também

- [Contexto e escopo](App-Contexto-e-Escopo)
- [Design system](App-Arquitetura-Design-System)
- [Estatística](App-Referencia-Estatistica)
- [ADR-0005 — Sem mapa coroplético](App-ADR-0005-sem-mapa-coropletico)
