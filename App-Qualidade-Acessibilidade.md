# Acessibilidade

_Area: qualidade · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

O estado de acessibilidade do app, o que já ajuda e o que precisa de atenção.

## Sumário

- [Contraste no tema escuro](#contraste-no-tema-escuro)
- [Semântica e leitores de tela](#semântica-e-leitores-de-tela)
- [Gráficos e a regra do valor em texto](#gráficos-e-a-regra-do-valor-em-texto)
- [Tamanhos de fonte e toque](#tamanhos-de-fonte-e-toque)
- [Pontos de atenção](#pontos-de-atenção)

## Contraste no tema escuro

O tema é escuro-único ([ADR-0004](App-ADR-0004-tema-escuro-fixo)),
então o contraste só precisa ser garantido sobre o fundo azul-almirante. O texto
principal (`Ink`, `#EAF2F7`) sobre `Navy900` tem contraste alto. Os níveis
`Ink3`/`Ink4` (48%/28%) são usados só em texto secundário e metadados — legíveis,
mas de baixo contraste por design.

> **Atenção**
> `Ink4` (opacidade ~28%) em textos pequenos (`labelSmall`, 9sp) fica próximo do
> limite de contraste WCAG. Aceitável para rótulos decorativos, arriscado para
> informação essencial. Vale auditar caso algum dado crítico use `Ink4`.

## Semântica e leitores de tela

- O botão de menu tem rótulo: `contentDescription = "Abrir menu de insights"`
  (`ui/NitroApp.kt:189`).
- A maioria dos ícones decorativos usa `contentDescription = null` de propósito
  (ex.: ícones dos itens da gaveta, `NitroDrawer.kt:237`), porque o texto ao lado
  já nomeia a ação — evita o TalkBack ler duas vezes.
- Os gráficos são desenhados em `Canvas` e **não** expõem semântica estruturada;
  quem depende de TalkBack lê os valores pelo texto que acompanha cada gráfico
  (ver abaixo).

## Gráficos e a regra do valor em texto

Todo gráfico do app também escreve o valor final como **texto**:

- `BarList` escreve o valor ao lado de cada barra (`Charts.kt:214`).
- `Histogram` escreve a contagem no topo de cada classe.
- `StatCard`/`CountUpText` mostram o número.
- `CorrelationMatrix` mostra `r` em cada célula.

Isso foi criado para robustez de animação, mas tem um efeito colateral bom de
acessibilidade: a informação numérica não fica presa só na forma visual.

## Tamanhos de fonte e toque

- A tipografia usa `sp` (escala com a preferência de fonte do sistema), não `dp` —
  o texto respeita o "tamanho da fonte" do aparelho.
- Alvos de toque: o botão de menu tem 42dp; itens da gaveta e pílulas de filtro
  têm bom padding. Chips do controle segmentado têm ~9dp de padding vertical —
  confortáveis.

## Pontos de atenção

| Ponto | Situação | Encaminhamento |
|---|---|---|
| Gráficos em Canvas sem semântica | Sem `contentDescription` estruturado | Considerar `Modifier.semantics` com resumo textual; backlog |
| `Ink4` em `labelSmall` | Contraste no limite | Auditar uso em dado essencial |
| Densidade de texto pequeno | Vários `bodySmall`/`labelSmall` | Testar com fonte grande do sistema |
| Sem teste de acessibilidade automatizado | Inexistente | Junto do backlog de testes ([estado](App-Meta-Estado-da-Documentacao)) |

> **Dica**
> Um teste manual rápido: ligue o TalkBack e o "tamanho de fonte máximo" do
> Android e percorra as nove telas. A regra do valor-em-texto deve manter todos os
> números audíveis; observe se algum painel corta conteúdo com fonte grande.

## Veja também

- [Design system](App-Arquitetura-Design-System)
- [Componentes](App-Referencia-Componentes)
- [ADR-0004 — Tema escuro fixo](App-ADR-0004-tema-escuro-fixo)
- [Desempenho](App-Qualidade-Desempenho)
