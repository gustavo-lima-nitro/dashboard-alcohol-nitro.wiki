# Design system

_Area: arquitetura · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Tokens de cor, tipografia, raios, easing e animações. Derivado do brandbook Nitro
(Pomelli), igual ao painel web. Tudo vive em `ui/theme/`.

## Sumário

- [Cores da marca](#cores-da-marca)
- [Escalas de tinta e superfície](#escalas-de-tinta-e-superfície)
- [Rampas de dado](#rampas-de-dado)
- [Tipografia](#tipografia)
- [Tema Material 3](#tema-material-3)
- [Raios e easing](#raios-e-easing)
- [Animações](#animações)

## Cores da marca

Definidas em `app/src/main/java/br/com/nitro/alcoholintel/ui/theme/Color.kt:11`
(e espelhadas em `res/values/colors.xml` para o `windowBackground`).

| Token (Kotlin) | Hex | Uso |
|---|---|---|
| `Navy` | `#003663` | Admiral Blue — halos de fundo |
| `Navy900` | `#00121F` | Fundo base do app e `windowBackground` |
| `Navy850` | `#001728` | `surface`, gaveta |
| `Navy800` | `#001E35` | `surfaceVariant` |
| `Navy700` | `#002945` | Superfície mais clara |
| `Chartreuse` | `#94C356` | Série de destilados, `secondary`, bordas |
| `Citron` | `#B9DA00` | Acento, série de cerveja, estado ativo, `primary` |
| `PureWhite` | `#FFFFFF` | Base do texto |
| `Gunmetal` | `#424242` | Neutro |
| `WineBlue` | `#2C6F96` | Série do vinho (fora da paleta institucional) |
| `Color_Error` | `#FF6B6B` | Só em avisos de erro |

## Escalas de tinta e superfície

O texto usa `#EAF2F7` (a "tinta" `Ink`) com quatro níveis de opacidade
(`Color.kt:24`):

| Token | Valor | Uso típico |
|---|---|---|
| `Ink` | `#EAF2F7` (100%) | Texto principal |
| `Ink2` | `≈72%` | Texto secundário |
| `Ink3` | `≈48%` | Legendas, metadados |
| `Ink4` | `≈28%` | Texto terciário, notas |
| `Surface1` | branco 3,5% | Cartões translúcidos |
| `Surface2` | branco 6% | Superfície um pouco mais forte |
| `LineGreen` | chartreuse 16% | Bordas verdes tênues |
| `LineWhite` | branco 9% | Divisores |

## Rampas de dado

> **Nota**
> A cor de **dado** só é escolhida em um lugar: as rampas abaixo. Nenhuma tela
> inventa cor de série; ela vem de `Metric` (ver
> [ADR-0001](App-ADR-0001-registro-unico-de-metricas)) ou destas rampas.

- `Ramp` (`Color.kt:35`) — rampa do coroplético (herdada do web), 7 paradas de
  azul-escuro a citron. Usada por `rampColor(t)` em `components/Charts.kt:504`.
- `DivNeg` / `DivPos` (`Color.kt:42`) — paleta divergente da matriz de
  correlação: azul para negativo, citron para positivo, `DivMid` no centro.
  Usada por `corrColor(r)` em `components/Charts.kt:494`.

## Tipografia

`Poppins` é a única família (`ui/theme/Type.kt:12`), com seis pesos embutidos em
`res/font/`:

| Peso | Recurso |
|---|---|
| ExtraLight (200) | `poppins_extralight` |
| Light (300) | `poppins_light` |
| Normal (400) | `poppins_regular` |
| Medium (500) | `poppins_medium` |
| SemiBold (600) | `poppins_semibold` |
| Bold (700) | `poppins_bold` |

`NitroTypography` (`Type.kt:25`) reproduz a hierarquia do dashboard: corpo em
peso 300, títulos em caixa-alta com *tracking* largo. Estilos-chave:

| Estilo Material | Uso no app | Tamanho / peso |
|---|---|---|
| `displaySmall` | Nome do país líder, valores de destaque | 30sp / Light |
| `headlineMedium` | Valor dos KPIs | 24sp / Light |
| `titleLarge` | Centro da rosca | 15sp / Medium, tracking 2 |
| `titleMedium` | Título de painel, topbar | 12,5sp / Medium, tracking 1,6 |
| `bodyLarge/Medium/Small` | Corpo | 14/12,5/11sp / Light |
| `labelLarge/Medium/Small` | Rótulos em caixa-alta | 11,5/10/9sp |

## Tema Material 3

`NitroTheme` (`ui/theme/Theme.kt:35`) aplica um `darkColorScheme` fixo. O mapa de
papéis (`Theme.kt:16`):

| Papel Material | Token | Papel Material | Token |
|---|---|---|---|
| `primary` | `Citron` | `background` | `Navy900` |
| `onPrimary` | `Navy900` | `onBackground` | `Ink` |
| `secondary` | `Chartreuse` | `surface` | `Navy850` |
| `tertiary` | `WineBlue` | `surfaceVariant` | `Navy800` |
| `outline` | `LineGreen` | `error` | `Color_Error` |

> **Importante**
> `isSystemInDarkTheme()` é **ignorado de propósito** (`Theme.kt:37`): o app é
> escuro por identidade de marca, não por preferência do sistema. Ver
> [ADR-0004](App-ADR-0004-tema-escuro-fixo).

## Raios e easing

- `Radius` (`Theme.kt:49`) — `lg = 18dp`, `md = 12dp`, `sm = 8dp` (os
  `--r-lg/--r-md/--r-sm` do dashboard).
- `NitroEase` (`Theme.kt:46`) — `CubicBezierEasing(0.22, 0.61, 0.36, 1)`, a curva
  de saída padrão (`--ease`) usada em quase todas as animações.

## Animações

A identidade é fortemente animada. Todas seguem `NitroEase`:

| Animação | Onde | Detalhe |
|---|---|---|
| Halos que respiram | `NitroBackground` (`components/Background.kt:28`) | Ciclo de 24 s sobre malha de 64 px |
| Cascata da gaveta | `DrawerItem` (`NitroDrawer.kt:186`) | Fade + deslize, `delay = index * 45` ms |
| Painéis escalonados | `Panel` (`components/Panel.kt:49`) | Entra por índice, `delay = index * 70` ms |
| KPIs que contam | `CountUpText` (`components/Charts.kt:63`) | Do valor **anterior** ao novo, não do zero |
| Barras em cascata | `BarList` (`components/Charts.kt:160`) | Crescem a partir de zero, escalonadas |
| Histograma progressivo | `Histogram` (`components/Charts.kt:292`) | Preenche por classe |
| Dispersão revelada | `ScatterPlot` (`components/Charts.kt:368`) | Pontos da esquerda p/ direita, depois a reta |
| Marca traçada | `NitroMark` (`NitroDrawer.kt:265`) | `PathMeasure` desenha o arco progressivamente |

> **Dica**
> Regra de robustez do dashboard mantida no app: **todo gráfico também escreve o
> valor final como texto**, para que uma animação interrompida nunca deixe uma
> barra vazia sem número. Ver [desempenho](App-Qualidade-Desempenho).

## Veja também

- [Componentes](App-Referencia-Componentes)
- [Visão geral de arquitetura](App-Arquitetura-Visao-Geral)
- [Acessibilidade](App-Qualidade-Acessibilidade)
- [ADR-0004 — Tema escuro fixo](App-ADR-0004-tema-escuro-fixo)
