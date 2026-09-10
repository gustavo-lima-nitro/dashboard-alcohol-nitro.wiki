# Documentação técnica — NitroDash

_Area: hub · Atualizado em: 2026-09-10 · Commit base: 94260d7 · Responsavel: agente documentador-site_

Hub da documentação do **dashboard de consumo de álcool da Nitro** (divisão de
*Deixa Comigo Bebidas*). Público-alvo: equipe de engenharia. Idioma: **pt-BR**.

O produto é um **dashboard analítico single-file** (HTML + CSS + JS em
`Dashboards/index.html`, sem dependências) que roda no navegador a partir de
`file://`, com duas capacidades opcionais servidas por HTTP (chat com IA sobre o
recorte filtrado e previsão do tempo) e um formulário de suporte que grava no
Supabase.

> **Nota**
> Esta documentação descreve **o que o código faz hoje** (commit `94260d7`). Ao
> alterar o código, atualize a página correspondente e o `commit_base` no
> frontmatter. Consulte as [convenções de documentação](Web-Meta-Convencoes-de-Documentacao)
> antes de editar.

## Mapa da documentação

### 00 · Visão geral
- [Contexto e escopo](Web-Contexto-e-Escopo) — o que é, para quem, fronteiras do sistema.
- [Stakeholders e fluxo de trabalho](Web-Stakeholders-e-Fluxo) — quem usa, quem mantém, ciclo do agente.
- [Glossário](Web-Glossario) — termos de negócio e técnicos.

### 01 · Arquitetura
- [Visão geral da arquitetura](Web-Arquitetura-Visao-Geral) — componentes e fluxo principal.
- [Modelo de estado (`S`)](Web-Arquitetura-Modelo-de-Estado) — campos, invariantes, estados válidos.
- [Pipeline de dados](Web-Arquitetura-Pipeline-de-Dados) — do drop do arquivo ao render.
- [Camada de apresentação](Web-Arquitetura-Camada-de-Apresentacao) — painéis, tokens visuais, acessibilidade.
- [Integrações externas](Web-Arquitetura-Integracoes) — chat Gemini, clima, Supabase, runtimes, deploy.
- [Registro de decisões (ADRs)](Web-ADRs) — decisões arquiteturais.

### 02 · Referência
- [Índice de símbolos](Web-Referencia-Indice-de-Simbolos) — símbolo → `arquivo:linha`.
- [Funções de dados](Web-Referencia-Funcoes-de-Dados) — `parseCSV`, `detectCols`, `ingest`, filtros.
- [Funções de render](Web-Referencia-Funcoes-de-Render) — `renderAll` e o render de cada painel.
- [Estatística e geometria](Web-Referencia-Estatistica) — `stats`, `pearson`, `linreg`, projeção, escalas.
- [Configuração](Web-Referencia-Configuracao) — `.env`, variáveis, flags, modos de runtime.

### 03 · Dados
- [Dicionário de dados](Web-Dados-Dicionario-de-Dados) — `drinks.csv`: colunas, tipos, domínio.
- [Qualidade e validação](Web-Dados-Qualidade-e-Validacao) — regras, casos degenerados, o que quebra o parser.
- [Esquema Supabase](Web-Dados-Esquema-Supabase) — tabela `suporte_mensagens`, RLS, migração.

### 04 · Operação
- [Ambiente local](Web-Operacao-Ambiente-Local) — `serve.ps1`, `server.mjs`, `file://`.
- [Build e deploy](Web-Operacao-Build-e-Deploy) — Vercel, `vercel.json`.
- [Runbooks](Web-Operacao-Runbooks) — sintoma → diagnóstico → ação.

### 05 · Qualidade
- [Estratégia de testes](Web-Qualidade-Estrategia-de-Testes) — loop de verificação real.
- [Segurança e privacidade](Web-Qualidade-Seguranca-e-Privacidade) — LGPD, segredos, RLS.
- [Desempenho](Web-Qualidade-Desempenho) — custo do TopoJSON inline, renders, gargalos.

### _meta
- [Estado da documentação](Web-Meta-Estado-da-Documentacao) — cobertura, lacunas, backlog.
- [Histórico de execuções](Web-Meta-Historico-de-Execucoes) — uma linha por rodada do agente.
- [Convenções de documentação](Web-Meta-Convencoes-de-Documentacao) — estilo e formatação.

## Estrutura do repositório

```
Dados/drinks.csv          dataset de exemplo (193 países) — somente leitura
Dashboards/index.html     o entregável: HTML + CSS + JS em um arquivo
Referencias/*.pdf         brand book (fonte visual)
serve.ps1                 servidor estático local (PowerShell)
server.mjs                servidor local com proxy das APIs (Node 18+)
supabase/*.sql            migração da tabela de suporte
Jornal/                   subprojeto editorial (fora do escopo do dashboard)
vercel.json               rewrite da raiz para o dashboard no deploy
.env / .env.example       variáveis de ambiente (o .env não é versionado)
```

## Veja também

- [Contexto e escopo](Web-Contexto-e-Escopo)
- [Visão geral da arquitetura](Web-Arquitetura-Visao-Geral)
- [Estado da documentação](Web-Meta-Estado-da-Documentacao)
