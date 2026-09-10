# Visão geral de arquitetura

_Area: arquitetura · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

## Sumário

- [Módulos Gradle](#módulos-gradle)
- [Camadas](#camadas)
- [Diagrama de componentes](#diagrama-de-componentes)
- [Fluxo de dados de ponta a ponta](#fluxo-de-dados-de-ponta-a-ponta)
- [Dependências externas](#dependências-externas)
- [Princípios de design](#princípios-de-design)

## Módulos Gradle

Projeto Gradle KTS de **um único módulo**:

| Módulo | Papel | Arquivo |
|---|---|---|
| `:app` | Todo o aplicativo | `app/build.gradle.kts` |

- Raiz: `settings.gradle.kts` — `rootProject.name = "NitroAlcoholIntelligence"`,
  `include(":app")`.
- Catálogo de versões centralizado em `gradle/libs.versions.toml`.
- Não há módulos de biblioteca, de teste separado nem de feature. Para o tamanho
  do app, um módulo basta.

## Camadas

Três camadas, sem injeção de dependências e sem repositório injetável — tudo é
alcançável por objetos e por um único `ViewModel`.

```
┌──────────────────────────────────────────────┐
│ UI (Compose)                                   │
│  MainActivity → NitroApp → NavHost → 9 telas   │
│  components/ (gráficos, cartões) · theme/      │
├──────────────────────────────────────────────┤
│ Estado                                         │
│  DashboardViewModel + DashboardState (StateFlow)│
├──────────────────────────────────────────────┤
│ Dados                                          │
│  DrinksRepository · Stats · Gazetteer · modelos │
│  assets/drinks.csv                             │
└──────────────────────────────────────────────┘
```

- **UI** só lê o estado e chama métodos do `ViewModel`. Nenhuma tela lê o CSV
  nem escolhe cores por conta própria.
- **Estado** é um `StateFlow<DashboardState>` único — ver
  [gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado).
- **Dados** são objetos sem estado (`object`): `DrinksRepository`, `Stats`,
  `Gazetteer`. As estatísticas são recalculadas sob demanda em cada tela — ver
  [camada de dados](App-Arquitetura-Camada-de-Dados).

## Diagrama de componentes

```mermaid
flowchart TD
    MA["MainActivity.kt<br/>onCreate → setContent"] --> NT["NitroTheme"]
    NT --> APP["NitroApp.kt<br/>Scaffold + Drawer + NavHost"]
    APP -->|observa| VM["DashboardViewModel<br/>StateFlow&lt;DashboardState&gt;"]
    VM -->|load no init| REPO["DrinksRepository"]
    REPO -->|abre asset| CSV[("assets/drinks.csv")]
    REPO -->|continentOf| GAZ["Gazetteer"]
    APP --> NAV["NavHost<br/>9 composable(rota)"]
    NAV --> SCR["screens/*Screen.kt"]
    SCR -->|Stats.summarize etc.| STATS["Stats"]
    SCR --> COMP["components/*<br/>Charts · Panel · Controls"]
    SCR --> THEME["theme/*<br/>Color · Type · Theme"]
```

## Fluxo de dados de ponta a ponta

1. `MainActivity.onCreate` liga edge-to-edge e chama `setContent { NitroTheme { NitroApp() } }`
   — `app/src/main/java/br/com/nitro/alcoholintel/MainActivity.kt:11`.
2. `NitroApp` obtém o `DashboardViewModel` por `viewModel()` e observa o estado
   com `collectAsStateWithLifecycle()` — `.../ui/NitroApp.kt:66`.
3. No `init` do `ViewModel`, `DrinksRepository.load` roda em `Dispatchers.IO` e
   preenche o estado; enquanto isso, `loading = true` mostra `NitroLoading`.
4. Cada tela lê `state.filtered` (o recorte) e chama funções de `Stats`.
5. Trocar métrica ou continente chama um método do `ViewModel`, que emite um novo
   `DashboardState`; as telas recompõem.

## Dependências externas

Do catálogo `gradle/libs.versions.toml`:

| Versão | Valor |
|---|---|
| AGP | `8.7.3` |
| Kotlin | `2.0.21` |
| Compose BOM | `2024.12.01` |
| Navigation Compose | `2.8.5` |
| Lifecycle | `2.8.7` |
| Activity Compose | `1.9.3` |
| Core KTX | `1.15.0` |

Bibliotecas: `core-ktx`, `lifecycle-runtime-ktx`, `lifecycle-viewmodel-compose`,
`lifecycle-runtime-compose`, `activity-compose`, Compose UI + `material3` +
`material-icons-extended`, `navigation-compose`. Nenhuma biblioteca de rede,
serialização ou DI — coerente com o app ser 100% local.

## Princípios de design

- **Um só registro de métricas** (`Metric.kt`) — [ADR-0001](App-ADR-0001-registro-unico-de-metricas).
- **Estado único, global para métrica e continentes** — [ADR-0002](App-ADR-0002-estado-unico-global).
- **Base embutida em assets, sem rede** — [ADR-0003](App-ADR-0003-base-embutida-sem-rede).
- **Tema escuro fixo por marca** — [ADR-0004](App-ADR-0004-tema-escuro-fixo).
- **Sem mapa coroplético** — [ADR-0005](App-ADR-0005-sem-mapa-coropletico).
- **Compose puro, sem DI** — [ADR-0006](App-ADR-0006-compose-puro-sem-di).

## Veja também

- [Gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado)
- [Camada de dados](App-Arquitetura-Camada-de-Dados)
- [Navegação](App-Arquitetura-Navegacao)
- [ADRs](App-ADRs)
- [Hub da documentação](App-Home)
