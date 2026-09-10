# Índice de símbolos

_Area: referencia · Atualizado em: 2026-09-10 · Commit base: 94260d7 · Responsavel: agente documentador-site_

Símbolo → `arquivo:linha` (commit `94260d7`). Linhas podem deslocar; confira com
`grep -n` se necessário. `Dashboards/index.html` abreviado como **IH**.

## Sumário

- [Estado e registros](#estado-e-registros)
- [Ingestão e parsing](#ingestão-e-parsing)
- [Estatística](#estatística)
- [Geometria e projeção](#geometria-e-projeção)
- [Filtros e escalas](#filtros-e-escalas)
- [Render](#render)
- [Controles e interação](#controles-e-interação)
- [Integrações (boot)](#integrações-boot)
- [server.mjs](#servermjs)

## Estado e registros

| Símbolo | Local | Ver |
| --- | --- | --- |
| `BRAND` | IH:986 | [config](Web-Referencia-Configuracao) |
| `RAMP`, `DIV_MID/NEG/POS`, `NODATA` | IH:990–997 | [estatística](Web-Referencia-Estatistica#escalas-de-cor) |
| `CONT_COLOR`, `CONT_ORDER`, `CONT_PT` | IH:999–1007 | — |
| `CONT_RAW` | IH:1010 | [pipeline](Web-Arquitetura-Pipeline-de-Dados) |
| `ALIAS_RAW` | IH:1020 | [pipeline](Web-Arquitetura-Pipeline-de-Dados) |
| `METRICS`, `M`, `MK` | IH:1135–1146 | [config](Web-Referencia-Configuracao) |
| `S` | IH:1149 | [modelo de estado](Web-Arquitetura-Modelo-de-Estado) |
| `WORLD` (TopoJSON) | IH:983 | [desempenho](Web-Qualidade-Desempenho) |

## Ingestão e parsing

| Símbolo | Local | Ver |
| --- | --- | --- |
| `norm` | IH:1041 | [funções de dados](Web-Referencia-Funcoes-de-Dados#norm) |
| `sniff` | IH:1097 | [funções de dados](Web-Referencia-Funcoes-de-Dados#sniff) |
| `parseCSV` | IH:1103 | [funções de dados](Web-Referencia-Funcoes-de-Dados#parsecsv) |
| `toNum` | IH:1121 | [funções de dados](Web-Referencia-Funcoes-de-Dados#tonum) |
| `detectCols` | IH:1243 | [funções de dados](Web-Referencia-Funcoes-de-Dados#detectcols) |
| `ingest` | IH:1258 | [funções de dados](Web-Referencia-Funcoes-de-Dados#ingest) |

## Estatística

| Símbolo | Local | Ver |
| --- | --- | --- |
| `stats` | IH:1066 | [estatística](Web-Referencia-Estatistica#stats) |
| `pearson` | IH:1076 | [estatística](Web-Referencia-Estatistica#pearson) |
| `linreg` | IH:1085 | [estatística](Web-Referencia-Estatistica#linreg) |

## Geometria e projeção

| Símbolo | Local | Ver |
| --- | --- | --- |
| `equalEarth` | IH:1164 | [estatística](Web-Referencia-Estatistica#geometria-e-projeção) |
| `topoDecode` | IH:1172 | [estatística](Web-Referencia-Estatistica#geometria-e-projeção) |
| `fixAntimeridian` | IH:1201 | [estatística](Web-Referencia-Estatistica#geometria-e-projeção) |
| `MAP_PATHS` | IH:1210 | [estatística](Web-Referencia-Estatistica#geometria-e-projeção) |

## Filtros e escalas

| Símbolo | Local | Ver |
| --- | --- | --- |
| `baseFiltered` | IH:1306 | [funções de dados](Web-Referencia-Funcoes-de-Dados#filtros) |
| `filtered` | IH:1312 | [funções de dados](Web-Referencia-Funcoes-de-Dados#filtros) |
| `recomputeBounds` | IH:1320 | [funções de dados](Web-Referencia-Funcoes-de-Dados#filtros) |
| `rampColor`, `corrColor`, `buildScale` | IH:1332–1346 | [estatística](Web-Referencia-Estatistica#escalas-de-cor) |

## Render

| Símbolo | Local |
| --- | --- |
| `renderAll` | IH:1389 |
| `renderStats` | IH:1412 |
| `renderMap` | IH:1456 |
| `renderRank` | IH:1503 |
| `renderCorr` | IH:1538 |
| `renderScatter` | IH:1571 |
| `renderHist` | IH:1634 |
| `renderContTab` | IH:1688 |
| `renderDataTab` | IH:1725 |
| `renderInsights` | IH:1754 |

Detalhe de cada um em [funções de render](Web-Referencia-Funcoes-de-Render).

## Controles e interação

| Símbolo | Local |
| --- | --- |
| `buildControls` | IH:1829 |
| `buildCountryList` | IH:1873 |
| `syncDual`, `onDual` | IH:1893, 1905 |
| `initMapInteractions` | IH:1912 |
| `loadFile` | IH:1976 |
| `resetAll` | IH:2003 |

## Integrações (boot)

| Símbolo | Local | Ver |
| --- | --- | --- |
| `boot` (IIFE) | IH:2011 | [integrações](Web-Arquitetura-Integracoes) |
| form de suporte | IH:2079 | [esquema Supabase](Web-Dados-Esquema-Supabase) |
| `CFG`, `parseEnv`, `bootConfig` | IH:2134–2152 | [config](Web-Referencia-Configuracao) |
| `initWeather`, `weatherIcon` | IH:2216, 2206 | [integrações](Web-Arquitetura-Integracoes) |
| `buildContext`, `SYSTEM_PROMPT` | IH:2288, 2325 | [integrações](Web-Arquitetura-Integracoes) |
| `callGeminiDirect`, `callGeminiProxy`, `sendChat` | IH:2374, 2409, 2424 | [integrações](Web-Arquitetura-Integracoes) |

## server.mjs

| Símbolo | Local | Ver |
| --- | --- | --- |
| `loadEnv` | server.mjs:21 | [config](Web-Referencia-Configuracao) |
| `SYSTEM_PROMPT` | server.mjs:54 | [integrações](Web-Arquitetura-Integracoes) |
| limites `CHAT_*`, `LIMITS` | server.mjs:70–79 | [segurança](Web-Qualidade-Seguranca-e-Privacidade) |
| `originOk`, `rateLimit`, `validateContents` | server.mjs:130, 142, 166 | [segurança](Web-Qualidade-Seguranca-e-Privacidade) |
| `askGemini`, `geminiBody` | server.mjs:203, 197 | [integrações](Web-Arquitetura-Integracoes) |

## Veja também

- [Funções de dados](Web-Referencia-Funcoes-de-Dados)
- [Funções de render](Web-Referencia-Funcoes-de-Render)
- [Estatística e geometria](Web-Referencia-Estatistica)
- [Configuração](Web-Referencia-Configuracao)
- [Hub da documentação](Web-Home)
