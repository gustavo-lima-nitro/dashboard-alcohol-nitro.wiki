# Visão geral da arquitetura

_Area: arquitetura · Atualizado em: 2026-09-10 · Commit base: 94260d7 · Responsavel: agente documentador-site_

## Sumário

- [Componentes](#componentes)
- [Fluxo principal](#fluxo-principal)
- [Camadas dentro de index.html](#camadas-dentro-de-indexhtml)
- [Acoplamentos deliberados](#acoplamentos-deliberados)

## Componentes

```mermaid
flowchart TB
  subgraph browser[Navegador]
    IH[index.html\nestado S + parser + geo + render + chat]
    fonts[[Google Fonts / Poppins]]
  end
  subgraph runtimes[Runtimes locais - opcionais]
    PS[serve.ps1\nestático puro]
    MJS[server.mjs\nestático + proxy /api/*]
  end
  subgraph cloud[Serviços externos - opcionais]
    G[Google Gemini]
    OWM[OpenWeatherMap]
    SB[(Supabase)]
  end
  IH -->|fetch stylesheet| fonts
  IH -. "modo direto" .-> G
  IH -. "modo direto" .-> OWM
  IH -->|form de suporte| SB
  MJS -->|proxy| G
  MJS -->|proxy| OWM
  PS --- IH
  MJS --- IH
```

O coração é `Dashboards/index.html`. Os runtimes existem apenas para servir o
arquivo por HTTP (necessário para ler o `.env` e, no `server.mjs`, para manter as
chaves fora do navegador). Ver [integrações](Web-Arquitetura-Integracoes) e
[ambiente local](Web-Operacao-Ambiente-Local).

## Fluxo principal

```mermaid
sequenceDiagram
  participant U as Usuário
  participant D as Dropzone/#file
  participant L as loadFile
  participant P as parseCSV + detectCols
  participant I as ingest
  participant B as recomputeBounds
  participant R as renderAll
  U->>D: arrasta drinks.csv
  D->>L: File
  L->>P: texto do arquivo
  P->>I: linhas + colunas detectadas
  I->>I: monta S.rows, resolve continente/alias, deriva total
  I->>B: estado carregado
  B->>B: define S.bounds e S.range
  L->>R: buildControls + renderAll
  R->>U: painéis desenhados + reveal()
```

Referência de código do fluxo: `Dashboards/index.html:1976` (`loadFile`) →
`parseCSV` (`:1103`) → `detectCols` (`:1243`) → `ingest` (`:1258`) →
`recomputeBounds` (`:1320`) → `renderAll` (`:1389`).

## Camadas dentro de index.html

| Camada | Responsabilidade | Símbolos-chave |
| --- | --- | --- |
| **Estado** | Fonte única de verdade | `const S` (`:1149`) |
| **Ingestão** | CSV → registros normalizados | `sniff`, `parseCSV`, `toNum`, `detectCols`, `ingest` |
| **Domínio geo** | TopoJSON → paths projetados | `topoDecode`, `equalEarth`, `fixAntimeridian`, `MAP_PATHS` |
| **Estatística** | Agregados e correlação | `stats`, `pearson`, `linreg` |
| **Filtros** | Recorte em dois estágios | `baseFiltered`, `filtered`, `recomputeBounds` |
| **Render** | Redraw completo por painel | `renderAll` + `render*` |
| **Controles** | Rail de filtros e interações | `buildControls`, `initMapInteractions`, `onDual` |
| **Integrações** | Config, clima, chat, suporte | `bootConfig`, `initWeather`, `sendChat`, form de suporte |

Detalhes: [pipeline de dados](Web-Arquitetura-Pipeline-de-Dados) e
[camada de apresentação](Web-Arquitetura-Camada-de-Apresentacao).

## Acoplamentos deliberados

- **Filtragem em dois estágios**: `baseFiltered()` (continente + país) alimenta os
  limites do slider; `filtered()` acrescenta o corte de faixa. Manter a separação
  ou o slider "briga consigo mesmo". Ver `Dashboards/index.html:1306`.
- **`METRICS` como registro único**: adicionar um tipo de bebida se faz lá, não em
  cada painel (`:1135`).
- **`CHAT_SYNC`**: ponteiro nulo até o boot que `renderAll()` chama para manter o
  resumo de filtros do chat em dia — o único acoplamento entre o núcleo e o chat
  (`:1388` e `:1403`).

Essas escolhas estão registradas como [ADRs](Web-ADRs).

## Veja também

- [Modelo de estado](Web-Arquitetura-Modelo-de-Estado)
- [Pipeline de dados](Web-Arquitetura-Pipeline-de-Dados)
- [Camada de apresentação](Web-Arquitetura-Camada-de-Apresentacao)
- [Integrações externas](Web-Arquitetura-Integracoes)
- [Hub da documentação](Web-Home)
