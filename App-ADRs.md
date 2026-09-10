# Registro de decisões de arquitetura (ADR)

_Area: adr · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Cada decisão relevante de arquitetura vive em um arquivo próprio, no formato
Contexto · Decisão · Alternativas · Consequências · Status · Data.

## Índice

| ADR | Título | Status |
|---|---|---|
| [0001](App-ADR-0001-registro-unico-de-metricas) | Registro único de métricas | Aceito |
| [0002](App-ADR-0002-estado-unico-global) | Estado único global para métrica e continentes | Aceito |
| [0003](App-ADR-0003-base-embutida-sem-rede) | Base embutida em assets, sem rede | Aceito |
| [0004](App-ADR-0004-tema-escuro-fixo) | Tema escuro fixo por marca | Aceito |
| [0005](App-ADR-0005-sem-mapa-coropletico) | Sem mapa coroplético; perfil por continente | Aceito |
| [0006](App-ADR-0006-compose-puro-sem-di) | Compose puro, sem injeção de dependências | Aceito |

## Como adicionar uma ADR

1. Copie o formato de qualquer ADR existente.
2. Numere sequencialmente (`ADR-000N-<slug>.md`).
3. Registre a data e o status inicial (`Proposto`).
4. Acrescente a linha na tabela acima e cite a ADR na página de arquitetura
   relevante.

## Veja também

- [Visão geral de arquitetura](App-Arquitetura-Visao-Geral)
- [Hub da documentação](App-Home)
