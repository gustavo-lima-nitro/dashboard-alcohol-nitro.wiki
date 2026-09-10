# Stakeholders e fluxo de trabalho

_Area: visao-geral · Atualizado em: 2026-09-10 · Commit base: 94260d7 · Responsavel: agente documentador-site_

## Sumário

- [Quem usa e quem mantém](#quem-usa-e-quem-mantém)
- [Ciclo de trabalho no código](#ciclo-de-trabalho-no-código)
- [Ciclo do agente de documentação](#ciclo-do-agente-de-documentação)

## Quem usa e quem mantém

| Papel | Responsabilidade |
| --- | --- |
| Analista Nitro | Consome o dashboard; reporta problemas pelo formulário de suporte. |
| Engenharia Nitro | Evolui `index.html`, `server.mjs`, `serve.ps1`, o deploy Vercel e a migração Supabase. |
| Agente `documentador-site` | Mantém esta árvore de documentação (roda toda sexta às 14h). |
| Suporte / triagem | Lê `public.suporte_mensagens` no painel do Supabase. |

## Ciclo de trabalho no código

Não há repositório com CI de testes automatizados; a verificação é **manual e
visual** (ver [estratégia de testes](Web-Qualidade-Estrategia-de-Testes)). O
fluxo típico de uma mudança:

```mermaid
flowchart TD
  edit[Editar index.html\ncom edições pontuais] --> preview[Abrir no navegador\nfile:// ou HTTP local]
  preview --> drop[Arrastar drinks.csv]
  drop --> check{Painéis ok?\nconsole limpo?}
  check -->|não| edit
  check -->|sim| modes[Testar os 3 modos:\nproxy / direto / off]
  modes --> done[Commit]
```

> **Atenção**
> `Dashboards/index.html` contém uma linha de ~100 KB (o TopoJSON inline na linha
> 983). **Nunca reescreva o arquivo inteiro com uma ferramenta de Write** — use
> edições pontuais, ou a linha do atlas será corrompida. Detalhe em
> [desempenho](Web-Qualidade-Desempenho).

## Ciclo do agente de documentação

O agente `documentador-site` roda semanalmente e opera em dois modos:

- **Modo A — há novidade**: documenta o que mudou e reconcilia o que ficou
  desatualizado.
- **Modo B — sem novidade**: aprofunda a documentação existente a partir do
  backlog em [`estado.md`](Web-Meta-Estado-da-Documentacao).

O histórico de cada rodada fica em
[`historico-execucoes.md`](Web-Meta-Historico-de-Execucoes).

## Veja também

- [Contexto e escopo](Web-Contexto-e-Escopo)
- [Estratégia de testes](Web-Qualidade-Estrategia-de-Testes)
- [Estado da documentação](Web-Meta-Estado-da-Documentacao)
- [Hub da documentação](Web-Home)
