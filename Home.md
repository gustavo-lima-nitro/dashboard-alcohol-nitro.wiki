# Wiki NitroDash

Documentação técnica dos dois produtos da plataforma de inteligência de consumo
de álcool da **Nitro** — divisão de tecnologia da *Deixa Comigo Bebidas*.
Público-alvo: a equipe de engenharia. Idioma: **pt-BR**.

Cada produto tem sua própria árvore de documentação, com nomes de página
prefixados por `Web-` e `App-`. Use a barra lateral para navegar, ou comece pelo
hub de cada um.

| Produto | O que é | Stack | Hub |
|---|---|---|---|
| 🖥️ **Painel web** | Dashboard single-file de consumo global de álcool, com mapa coroplético, chat sobre os dados filtrados e clima na topbar | HTML + CSS + JS em um arquivo, zero dependência · Gemini · Supabase · Vercel | [Documentação do painel web](Web-Home) |
| 📱 **App Android** | A contraparte móvel do painel, com um insight por tela e a base embutida no aparelho | Kotlin · Jetpack Compose · Material 3 · minSdk 24 | [Documentação do app](App-Home) |

## Por onde começar

**Se você vai mexer no painel web:**

1. [Contexto e escopo](Web-Contexto-e-Escopo) — o quê e por quê
2. [Visão geral da arquitetura](Web-Arquitetura-Visao-Geral) — como as peças se encaixam
3. [Pipeline de dados](Web-Arquitetura-Pipeline-de-Dados) — do arquivo solto ao painel renderizado
4. [Modelo de estado (objeto `S`)](Web-Arquitetura-Modelo-de-Estado) — o coração do dashboard
5. [Ambiente local](Web-Operacao-Ambiente-Local) — como rodar

**Se você vai mexer no app Android:**

1. [Contexto e escopo](App-Contexto-e-Escopo) — o quê e por quê
2. [Visão geral da arquitetura](App-Arquitetura-Visao-Geral) — módulos e camadas
3. [Gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado) — o coração do app
4. [Navegação](App-Arquitetura-Navegacao) — como o usuário anda entre telas
5. [Ambiente de desenvolvimento](App-Operacao-Ambiente-de-Desenvolvimento) — como rodar

**Se você quer entender a relação entre os dois:** comece pela
[paridade com o site](App-Paridade-com-o-Site), que lista tela a tela o que é
igual e o que difere.

## Decisões de arquitetura

As decisões estruturais de cada produto estão registradas como ADRs. Os dois
projetos numeram a partir de `0001` de forma independente — por isso o prefixo
na wiki importa: [ADR-0001 do painel web](Web-ADR-0001-single-file-zero-dependencia)
e [ADR-0001 do app](App-ADR-0001-registro-unico-de-metricas) tratam de assuntos
diferentes.

- [ADRs do painel web](Web-ADRs) — 7 decisões
- [ADRs do app Android](App-ADRs) — 6 decisões

## Convenções desta wiki

- Cada página abre com uma linha de metadados em itálico (área, data de
  atualização, commit base e responsável), convertida do frontmatter da
  documentação de origem.
- Caminhos de código aparecem como `código inline`, nunca como link — a wiki não
  alcança os arquivos do repositório.
- O código-fonte é a fonte de verdade. Quando esta wiki divergir do código, o
  código vence, e a divergência deve ser registrada no estado da documentação
  do projeto correspondente ([painel web](Web-Meta-Estado-da-Documentacao) ·
  [app](App-Meta-Estado-da-Documentacao)).
- A documentação de origem vive em `Documentacao/` no repositório do painel web
  e em `Documentacao/` no projeto do app. Alterações devem ser feitas lá e
  republicadas aqui, não editadas direto na wiki.

## Veja também

- [Estado e lacunas da documentação do painel web](Web-Meta-Estado-da-Documentacao)
- [Estado e lacunas da documentação do app](App-Meta-Estado-da-Documentacao)
- [Convenções de documentação do painel web](Web-Meta-Convencoes-de-Documentacao)
- [Convenções de documentação do app](App-Meta-Convencoes-de-Documentacao)
