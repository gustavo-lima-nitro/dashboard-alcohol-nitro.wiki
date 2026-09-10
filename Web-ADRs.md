# Registro de decisões arquiteturais (ADRs)

_Area: arquitetura · Atualizado em: 2026-09-10 · Commit base: 94260d7 · Responsavel: agente documentador-site_

Decisões relevantes do NitroDash, hoje implícitas no código, registradas em
formato ADR: **Contexto · Decisão · Alternativas · Consequências · Status · Data**.

## Índice

| ADR | Título | Status |
| --- | --- | --- |
| [ADR-0001](Web-ADR-0001-single-file-zero-dependencia) | Dashboard single-file, zero dependência | Aceito |
| [ADR-0002](Web-ADR-0002-geo-sem-biblioteca) | Geometria hand-rolled (sem biblioteca de mapa) | Aceito |
| [ADR-0003](Web-ADR-0003-dois-runtimes-env) | Dois runtimes para o `.env` (direto vs proxy) | Aceito |
| [ADR-0004](Web-ADR-0004-render-full-redraw) | Renderização por redraw completo | Aceito |
| [ADR-0005](Web-ADR-0005-metrics-registro-unico) | `METRICS` como registro único | Aceito |
| [ADR-0006](Web-ADR-0006-gemini-fallback-e-thinking) | Cadeia de fallback Gemini e tratamento de "thinking" | Aceito |
| [ADR-0007](Web-ADR-0007-supabase-rls-insert-only) | Suporte no Supabase com RLS só de INSERT | Aceito |

> **Nota**
> Ao tomar uma decisão nova ou substituir uma existente, crie
> `ADR-<n>-<slug>.md` seguindo o formato e atualize esta tabela. Não reescreva um
> ADR aceito; marque-o como "Substituído" e aponte para o novo.

## Veja também

- [Visão geral da arquitetura](Web-Arquitetura-Visao-Geral)
- [Integrações externas](Web-Arquitetura-Integracoes)
- [Hub da documentação](Web-Home)
