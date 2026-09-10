# Índice de símbolos

_Area: referencia · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Mapa de símbolo → arquivo:linha, para localizar rápido qualquer tipo, composable
ou função pública. Caminhos relativos à raiz do projeto (`app/…`). Base:
`app/src/main/java/br/com/nitro/alcoholintel/`.

## Sumário

- [Raiz](#raiz)
- [Dados](#dados)
- [UI — app e navegação](#ui--app-e-navegação)
- [UI — componentes](#ui--componentes)
- [UI — telas](#ui--telas)
- [UI — tema](#ui--tema)

## Raiz

| Símbolo | Tipo | Arquivo:linha |
|---|---|---|
| `MainActivity` | Activity | `MainActivity.kt:10` |
| `DashboardState` | data class | `DashboardViewModel.kt:23` |
| `DashboardViewModel` | AndroidViewModel | `DashboardViewModel.kt:48` |

## Dados

| Símbolo | Tipo | Arquivo:linha |
|---|---|---|
| `Country` | data class | `data/Country.kt:7` |
| `Country.value(metric)` | fun | `data/Country.kt:15` |
| `Metric` | enum | `data/Metrics.kt:13` |
| `Continent` | enum | `data/Metrics.kt:33` |
| `Summary` | data class | `data/Stats.kt:11` |
| `Stats` | object | `data/Stats.kt:26` |
| `Bin` | data class | `data/Stats.kt:129` |
| `DrinksRepository` | object | `data/DrinksRepository.kt:12` |
| `Gazetteer` | object | `data/Gazetteer.kt:12` |

## UI — app e navegação

| Símbolo | Tipo | Arquivo:linha |
|---|---|---|
| `NitroApp` | @Composable | `ui/NitroApp.kt:66` |
| `NitroNavHost` (privado) | @Composable | `ui/NitroApp.kt:123` |
| `NitroTopBar` (privado) | @Composable | `ui/NitroApp.kt:166` |
| `Destination` | enum | `ui/Destinations.kt:20` |
| `NitroDrawerSheet` | @Composable | `ui/NitroDrawer.kt:73` |
| `NitroMark` | @Composable | `ui/NitroDrawer.kt:265` |
| `PulseDot` | @Composable | `ui/NitroDrawer.kt:327` |
| `OrbitAccent` | @Composable | `ui/NitroDrawer.kt:357` |
| `NitroLoading` | @Composable | `ui/NitroDrawer.kt:390` |

## UI — componentes

| Símbolo | Tipo | Arquivo:linha |
|---|---|---|
| `NitroBackground` | @Composable | `ui/components/Background.kt:28` |
| `Panel` | @Composable | `ui/components/Panel.kt:49` |
| `EmptyNote` | @Composable | `ui/components/Panel.kt:110` |
| `MetaRow` | @Composable | `ui/components/Panel.kt:124` |
| `MetricSelector` | @Composable | `ui/components/Controls.kt:50` |
| `ContinentFilter` | @Composable | `ui/components/Controls.kt:124` |
| `MiniSelector` | @Composable | `ui/components/Controls.kt:202` |
| `CountUpText` | @Composable | `ui/components/Charts.kt:63` |
| `StatCard` | @Composable | `ui/components/Charts.kt:87` |
| `BarList` / `BarDatum` | @Composable / data | `ui/components/Charts.kt:160` / `:145` |
| `StackedBar` | @Composable | `ui/components/Charts.kt:257` |
| `Histogram` | @Composable | `ui/components/Charts.kt:292` |
| `ScatterPlot` / `ScatterPoint` | @Composable / data | `ui/components/Charts.kt:368` / `:361` |
| `CorrelationMatrix` | @Composable | `ui/components/Charts.kt:434` |
| `DonutChart` | @Composable | `ui/components/Charts.kt:521` |
| `LegendSwatch` | @Composable | `ui/components/Charts.kt:567` |
| `IntensityBar` | @Composable | `ui/components/Charts.kt:588` |
| `corrColor` / `rampColor` / `pct` | fun | `ui/components/Charts.kt:494` / `:504` / `:611` |
| `fmt` / `fmtCompact` / `fmtR` | fun | `ui/components/Format.kt:13` / `:23` / `:35` |

## UI — telas

| Símbolo | Rota | Arquivo:linha |
|---|---|---|
| `ScreenShell` | — | `ui/screens/ScreenShell.kt:22` |
| `OverviewScreen` | `overview` | `ui/screens/OverviewScreen.kt:40` |
| `RankingScreen` | `ranking` | `ui/screens/RankingScreen.kt:32` |
| `ContinentsScreen` | `continents` | `ui/screens/ContinentsScreen.kt:61` |
| `DistributionScreen` | `distribution` | `ui/screens/DistributionScreen.kt:34` |
| `CorrelationScreen` | `correlation` | `ui/screens/CorrelationScreen.kt:41` |
| `ScatterScreen` | `scatter` | `ui/screens/ScatterScreen.kt:41` |
| `InsightsScreen` | `insights` | `ui/screens/InsightsScreen.kt:46` |
| `DataScreen` | `data` | `ui/screens/DataScreen.kt:61` |
| `FiltersScreen` | `filters` | `ui/screens/FiltersScreen.kt:29` |

## UI — tema

| Símbolo | Tipo | Arquivo:linha |
|---|---|---|
| Tokens de cor | `val Color` | `ui/theme/Color.kt:11` |
| `Ramp` / `DivNeg` / `DivPos` | `val List<Color>` | `ui/theme/Color.kt:35` / `:42` / `:43` |
| `Poppins` / `NitroTypography` | FontFamily / Typography | `ui/theme/Type.kt:12` / `:25` |
| `NitroTheme` | @Composable | `ui/theme/Theme.kt:35` |
| `NitroEase` | Easing | `ui/theme/Theme.kt:46` |
| `Radius` | object | `ui/theme/Theme.kt:49` |

## Veja também

- [Telas](App-Referencia-Telas)
- [Componentes](App-Referencia-Componentes)
- [Modelos e tipos](App-Referencia-Modelos-e-Tipos)
- [Estatística](App-Referencia-Estatistica)
- [Hub da documentação](App-Home)
