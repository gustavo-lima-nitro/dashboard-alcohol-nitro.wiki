# Convenções de documentação

_Area: meta · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Regras de estilo e formatação de toda a árvore `Documentacao/`. Existem para que
páginas escritas em execuções diferentes do agente pareçam ter sido escritas pela
mesma mão.

## Sumário

- [Idioma e tom](#idioma-e-tom)
- [Frontmatter](#frontmatter)
- [Estrutura de cada página](#estrutura-de-cada-página)
- [Referências a código](#referências-a-código)
- [Diagramas](#diagramas)
- [Blocos de destaque](#blocos-de-destaque)
- [Referências cruzadas](#referências-cruzadas)
- [O que nunca escrever](#o-que-nunca-escrever)

## Idioma e tom

- **pt-BR** em tudo. Termos técnicos consagrados em inglês (composable, layout,
  parser, scope) podem ficar em inglês, sem itálico obrigatório.
- Tom técnico e direto, sem marketing. Frases curtas. Voz ativa.
- Nada de "TODO: descrever". Se um ponto não pôde ser apurado, escreva o que se
  sabe e registre a lacuna em [estado](App-Meta-Estado-da-Documentacao).

## Frontmatter

Todo arquivo `.md` começa com o bloco YAML:

```yaml
---
titulo: <título humano da página>
area: <visao-geral | arquitetura | referencia | dados | operacao | qualidade | meta | hub | adr>
atualizado_em: AAAA-MM-DD
commit_base: <sha curto ou "sem-git">
responsavel: agente documentador-app
---
```

O projeto **não** tem git (verificado nesta execução), então `commit_base` é
sempre `sem-git` até que um repositório seja inicializado.

## Estrutura de cada página

- Um único `# H1` por arquivo; hierarquia sem pular níveis (`##` → `###`).
- **Sumário** (lista de links internos) em páginas com mais de três seções.
- Toda página termina com uma seção `## Veja também` com 2 a 5 links relativos.
- Nenhuma página órfã: o [hub](App-Home) linka todas, e cada página linka de
  volta ao hub (direta ou indiretamente pela seção "Veja também").

## Referências a código

- Sempre `caminho/arquivo.kt:linha` em backticks. Exemplo:
  `app/src/main/java/br/com/nitro/alcoholintel/data/Stats.kt:63`.
- Caminhos são relativos à **raiz do projeto** (`app/…`), não à pasta de docs.
- Assinaturas de composables sempre completas, com anotações (`@Composable`,
  `@Preview`, `@OptIn`). Blocos de código Kotlin com no máximo ~15 linhas, só
  quando o trecho for essencial.

## Diagramas

Diagramas em blocos ` ```mermaid `, preferidos por versionarem como texto:

- `flowchart` — grafo de navegação, fluxo de dados
- `stateDiagram-v2` — máquina de estados
- `sequenceDiagram` — ordem de carregamento
- `classDiagram` — modelos e tipos

## Blocos de destaque

Use os alertas do GitHub, com parcimônia:

> [!NOTE] contexto útil, não crítico.

> [!TIP] atalho ou boa prática.

> [!WARNING] risco de erro ou pegadinha.

> [!IMPORTANT] algo que não pode ser esquecido.

## Referências cruzadas

Ao citar um conceito coberto em outra página, use link relativo em vez de
repetir a explicação — por exemplo
[gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado). Cada
conceito tem **um dono**: a página que o explica em detalhe; as demais linkam.

## O que nunca escrever

Ver [segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade) para o
detalhe. Em resumo: nunca copiar para a documentação senhas, tokens, chaves,
keystores, conteúdo de `local.properties` ou qualquer PII. Documente apenas os
**nomes** das propriedades, com valor mascarado (`sdk.dir=<caminho local do dev>`).

## Veja também

- [Hub da documentação](App-Home)
- [Estado da documentação](App-Meta-Estado-da-Documentacao)
- [Histórico de execuções](App-Meta-Historico-de-Execucoes)
- [Segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade)
