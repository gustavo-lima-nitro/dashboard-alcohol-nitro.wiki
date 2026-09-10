# Componentes

_Area: referencia · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Composables reutilizáveis em `ui/components/`. Cada seção traz a **assinatura
completa** e os parâmetros. Base:
`app/src/main/java/br/com/nitro/alcoholintel/ui/components/`.

## Sumário

- [Estrutura: Panel, EmptyNote, MetaRow](#estrutura-panel-emptynote-metarow)
- [Controles: MetricSelector, ContinentFilter, MiniSelector](#controles)
- [Cartões e contadores: StatCard, CountUpText](#cartões-e-contadores)
- [Gráficos: BarList, StackedBar, Histogram, ScatterPlot, DonutChart, CorrelationMatrix](#gráficos)
- [Auxiliares de gráfico: LegendSwatch, IntensityBar](#auxiliares-de-gráfico)
- [Formatação: fmt, fmtCompact, fmtR, pct](#formatação)
- [Fundo: NitroBackground](#fundo)

## Estrutura: Panel, EmptyNote, MetaRow

### Panel

`components/Panel.kt:49` — o cartão de painel do dashboard: superfície
translúcida, borda verde, título em caixa-alta e nota opcional. Entra com fade +
deslize escalonado por `index`.

```kotlin
@Composable
fun Panel(
    title: String,
    note: String? = null,
    index: Int = 0,
    modifier: Modifier = Modifier,
    content: @Composable ColumnScope.() -> Unit,
)
```

| Parâmetro | Padrão | Papel |
|---|---|---|
| `title` | — | Título em caixa-alta |
| `note` | `null` | Nota à direita (ex.: contagem) |
| `index` | `0` | Ordem de entrada (`delay = index * 70` ms) |
| `content` | — | Corpo do painel |

### EmptyNote

`components/Panel.kt:110` — aviso padrão de recorte vazio. Nenhum painel pode
ficar em branco.

```kotlin
@Composable
fun EmptyNote(text: String = "Sem dados no filtro atual.")
```

### MetaRow

`components/Panel.kt:124` — linha rótulo → valor, usada em legendas e rodapés.

```kotlin
@Composable
fun MetaRow(label: String, value: String)
```

## Controles

### MetricSelector

`components/Controls.kt:50` — controle segmentado do tipo de bebida; pílula que
troca de cor animada.

```kotlin
@Composable
fun MetricSelector(
    selected: Metric,
    onSelect: (Metric) -> Unit,
    modifier: Modifier = Modifier,
)
```

Itera `Metric.ordered`; o chip ativo ganha fundo `Citron` e peso SemiBold.

### ContinentFilter

`components/Controls.kt:124` — filtro horizontal de continentes. Começa com tudo
selecionado.

```kotlin
@Composable
fun ContinentFilter(
    selected: Set<Continent>,
    available: List<Continent>,
    onToggle: (Continent) -> Unit,
    onAll: () -> Unit,
    modifier: Modifier = Modifier,
)
```

| Parâmetro | Papel |
|---|---|
| `selected` | Continentes marcados |
| `available` | Continentes presentes na base |
| `onToggle` | Alterna um continente |
| `onAll` | Marca "Todos" (ativo quando `selected.size == available.size`) |

Cada pílula tem um ponto na cor do continente; a pílula "Todos" não tem ponto.

### MiniSelector

`components/Controls.kt:202` — seletor compacto por índice, para escolhas locais
de tela (TOP N, ordenação, eixo).

```kotlin
@Composable
fun MiniSelector(
    label: String,
    options: List<String>,
    selectedIndex: Int,
    onSelect: (Int) -> Unit,
    modifier: Modifier = Modifier,
)
```

## Cartões e contadores

### StatCard

`components/Charts.kt:87` — cartão de KPI com rótulo, valor animado, unidade e
metadado. `value == null` mostra travessão.

```kotlin
@Composable
fun StatCard(
    label: String,
    value: Double?,
    decimals: Int,
    unit: String?,
    meta: String,
    compact: Boolean = true,
    modifier: Modifier = Modifier,
)
```

| Parâmetro | Padrão | Papel |
|---|---|---|
| `decimals` | — | Casas decimais |
| `unit` | — | Unidade (ex.: `L`); `null` omite |
| `meta` | — | Linha inferior (ex.: "litros de álcool puro") |
| `compact` | `true` | Usa `fmtCompact` (k/M) no valor |

### CountUpText

`components/Charts.kt:63` — número que "conta" do valor **anterior** ao novo (não
do zero), como o `countUp` do dashboard.

```kotlin
@Composable
fun CountUpText(
    value: Double,
    decimals: Int,
    style: TextStyle,
    color: Color,
    compact: Boolean = false,
    durationMillis: Int = 640,
)
```

## Gráficos

### BarList / BarDatum

`components/Charts.kt:160` (dado em `:145`) — ranking em barras horizontais que
crescem em cascata. O valor final também é escrito como texto.

```kotlin
data class BarDatum(
    val label: String,
    val value: Double,
    val subtitle: String? = null,
    val color: Color = Citron,
)

@Composable
fun BarList(
    data: List<BarDatum>,
    valueDecimals: Int,
    modifier: Modifier = Modifier,
    onBarClick: ((BarDatum) -> Unit)? = null,
)
```

### StackedBar

`components/Charts.kt:257` — barra empilhada de composição (cerveja/destilados/
vinho), cada faixa entrando em sequência.

```kotlin
@Composable
fun StackedBar(
    parts: List<Pair<Color, Double>>,
    modifier: Modifier = Modifier,
    height: Dp = 8.dp,
)
```

### Histogram

`components/Charts.kt:292` — histograma que preenche progressivamente; cada barra
mostra a contagem no topo.

```kotlin
@Composable
fun Histogram(
    bins: List<Bin>,
    barColor: Color,
    decimals: Int,
    modifier: Modifier = Modifier,
)
```

### ScatterPlot / ScatterPoint

`components/Charts.kt:368` (dado em `:361`) — nuvem de pontos revelada da esquerda
para a direita; a reta de ajuste é traçada depois (a partir de `reveal > 0,55`).

```kotlin
data class ScatterPoint(val x: Double, val y: Double, val color: Color)

@Composable
fun ScatterPlot(
    points: List<ScatterPoint>,
    fit: Pair<Double, Double>?,
    modifier: Modifier = Modifier,
)
```

### DonutChart

`components/Charts.kt:521` — rosca animada com rótulo/valor no centro, para a
divisão por tipo de bebida.

```kotlin
@Composable
fun DonutChart(
    slices: List<Pair<Color, Double>>,
    centerLabel: String,
    centerValue: String,
    modifier: Modifier = Modifier,
)
```

### CorrelationMatrix

`components/Charts.kt:434` — heatmap 4×4 de Pearson, escala divergente. Cabeçalho
truncado em 4 caracteres. Diagonal mostra "1".

```kotlin
@Composable
fun CorrelationMatrix(
    labels: List<String>,
    values: List<List<Double?>>,
    modifier: Modifier = Modifier,
)
```

A cor de célula vem de `corrColor(r)` (`Charts.kt:494`); o texto fica escuro
quando `r > 0,55` para contraste sobre o citron.

## Auxiliares de gráfico

- `LegendSwatch(color, label, value)` (`Charts.kt:567`) — quadrinho + rótulo +
  valor.
- `IntensityBar(fraction, color)` (`Charts.kt:588`) — barra de intensidade das
  células de tabela; anima o preenchimento.

## Formatação

`components/Format.kt` — formatação numérica pt-BR (milhar com ponto, decimal com
vírgula, via `DecimalFormatSymbols(Locale("pt","BR"))`).

| Função | Linha | Papel |
|---|---|---|
| `fmt(v, dec)` | `Format.kt:13` | `dec` casas + separador de milhar; nulo/NaN/∞ → "—" |
| `fmtCompact(v)` | `Format.kt:23` | Compacta a partir de mil (`k`, `M`) para caber em cartão |
| `fmtR(r)` | `Format.kt:35` | Correlação com sinal explícito (`+0,72`) |
| `pct(part, whole)` | `Charts.kt:611` | Percentual arredondado; `whole == 0` → "—" |

## Fundo

`NitroBackground(content)` (`components/Background.kt:28`) — os três halos radiais
sobre azul-almirante, com malha de 64 px. Halos "respiram" em 24 s. Detalhe em
[design system](App-Arquitetura-Design-System#animações) e custo em
[desempenho](App-Qualidade-Desempenho).

## Veja também

- [Telas](App-Referencia-Telas)
- [Design system](App-Arquitetura-Design-System)
- [Índice de símbolos](App-Referencia-Indice-de-Simbolos)
- [Desempenho](App-Qualidade-Desempenho)
