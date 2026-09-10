# Contexto e escopo

_Area: visao-geral · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

## Sumário

- [O que é](#o-que-é)
- [Para quem](#para-quem)
- [Fronteiras do sistema](#fronteiras-do-sistema)
- [O que o app faz](#o-que-o-app-faz)
- [O que o app não faz](#o-que-o-app-não-faz)
- [Diagrama de contexto](#diagrama-de-contexto)

## O que é

O **Nitro Alcohol Intelligence** é a versão Android do dashboard de inteligência
de consumo de álcool da Nitro (divisão Deixa Comigo Bebidas). Onde o painel web
`Dashboards/index.html` é uma página única com todos os insights lado a lado, o
app quebra cada insight em **uma tela própria**, acessível por um menu hambúrguer
no canto superior esquerdo.

A base de dados — consumo de cerveja, destilados, vinho e álcool puro total por
país — viaja **embutida** em `app/src/main/assets/drinks.csv` (193 países). Não
existe uma única chamada de rede no app.

## Para quem

- **Usuário final:** analistas e time comercial da Nitro que já usam o painel web
  e querem a mesma leitura no telefone.
- **Público desta documentação:** a equipe de engenharia que mantém o app.

## Fronteiras do sistema

O app é **autocontido**. Não há back-end, não há autenticação, não há telemetria.
Tudo o que ele precisa está no APK:

| Recurso | Origem | Sai do aparelho? |
|---|---|---|
| Base de países | `assets/drinks.csv` (embutida) | Não |
| De-para país→continente | `Gazetteer.kt` (código) | Não |
| Tipografia Poppins | `res/font/` (embutida) | Não |
| Ícone / marca | `res/drawable/`, desenho vetorial | Não |

> **Importante**
> A ausência de rede é uma garantia de projeto, não um acaso. Ver
> [segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade). Se
> qualquer dependência de rede for introduzida, esta documentação e a garantia
> "nenhum dado sai do aparelho" precisam ser revistas na mesma mudança.

## O que o app faz

Nove telas, todas derivadas do mesmo recorte global (ver
[gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado)):

1. **Visão geral** — país líder, sete KPIs e divisão por tipo de bebida.
2. **Ranking** — países ordenados pela métrica ativa.
3. **Perfil por continente** — média, dispersão e mix por região.
4. **Distribuição** — histograma por Sturges, quartis e assimetria.
5. **Correlação** — matriz 4×4 de Pearson.
6. **Dispersão & regressão** — nuvem de pontos com reta de mínimos quadrados.
7. **Insights automáticos** — até seis leituras derivadas do recorte.
8. **Base filtrada** — tabela com busca e detalhe por país.
9. **Filtros** — métrica e continentes (o recorte global).

O detalhe de cada tela está em [referência de telas](App-Referencia-Telas).

## O que o app não faz

- **Não edita dados.** A base é somente leitura.
- **Não tem mapa coroplético.** O recorte geográfico é entregue como
  [perfil por continente](App-Referencia-Telas#perfil-por-continente) — ver a
  decisão em [ADR-0005](App-ADR-0005-sem-mapa-coropletico).
- **Não persiste preferências.** Cada abertura começa do estado inicial
  (métrica Total, todos os continentes selecionados).
- **Não tem variante clara.** O tema é escuro por definição de marca —
  [ADR-0004](App-ADR-0004-tema-escuro-fixo).

## Diagrama de contexto

```mermaid
flowchart LR
    user([Analista Nitro]) -->|toca, filtra| app[App Android<br/>Nitro Alcohol Intelligence]
    csv[(assets/drinks.csv<br/>193 países)] -->|leitura única no start| app
    app -.->|nenhuma chamada de rede| net[[Internet]]
    web[Painel web<br/>Dashboards_alcohol] -.->|mesma leitura, outro formato| app
    style net stroke-dasharray: 5 5,color:#999
    style web stroke-dasharray: 3 3
```

## Veja também

- [Paridade com o site](App-Paridade-com-o-Site)
- [Visão geral de arquitetura](App-Arquitetura-Visao-Geral)
- [Glossário](App-Glossario)
- [Hub da documentação](App-Home)
