# Estatística

_Area: referencia · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Todos os cálculos vivem em `object Stats`
(`app/src/main/java/br/com/nitro/alcoholintel/data/Stats.kt:26`). Funções puras,
testáveis sem Android. Regra transversal: **nulos são descartados**, nunca
tratados como zero.

## Sumário

- [summarize](#summarize)
- [Quantis](#quantis)
- [Desvio padrão](#desvio-padrão)
- [Pearson](#pearson)
- [Ajuste linear](#ajuste-linear)
- [Histograma por Sturges](#histograma-por-sturges)
- [Força da correlação](#força-da-correlação)
- [Custo computacional](#custo-computacional)

## summarize

`Stats.summarize(values: List<Double?>): Summary` (`Stats.kt:28`). Descarta nulos,
ordena e devolve um [`Summary`](App-Referencia-Modelos-e-Tipos#summary). Série vazia devolve
`Summary(0, 0.0, null, …)` — o estado de recorte vazio.

```kotlin
fun summarize(values: List<Double?>): Summary {
    val v = values.filterNotNull().sorted()
    if (v.isEmpty()) return Summary(0, 0.0, null, null, null, null, null, null, null)
    val n = v.size
    val sum = v.sum()
    val mean = sum / n
    val sd = if (n > 1) sqrt(v.sumOf { (it - mean) * (it - mean) } / (n - 1)) else 0.0
    return Summary(n, sum, mean, quantile(v, 0.5), sd, v.first(), v.last(),
        quantile(v, 0.25), quantile(v, 0.75))
}
```

## Quantis

`quantile(sorted, p)` (`Stats.kt:50`, privado) — **interpolação linear** sobre a
lista já ordenada. Mediana = `quantile(v, 0.5)`, quartis = `0.25`/`0.75`.

```kotlin
val pos = (sorted.size - 1) * p
val lo = pos.toInt()
val hi = minOf(lo + 1, sorted.size - 1)
val frac = pos - lo
return sorted[lo] + (sorted[hi] - sorted[lo]) * frac
```

> **Nota**
> A função **assume a lista ordenada**. Só é chamada de dentro de `summarize`,
> que ordena antes. Se for reusada em outro ponto, ordene primeiro.

## Desvio padrão

Amostral, denominador `n − 1` (`Stats.kt:35`). Com `n == 1` não há dispersão a
estimar, então `sd = 0.0`. O CV (`Summary.cv`) deriva daí: `sd / mean * 100`,
nulo quando a média é zero.

## Pearson

`Stats.pearson(xs, ys): Double?` (`Stats.kt:63`) — correlação linear sobre os
pares em que **ambos** os lados existem. Devolve nulo se sobrarem menos de 3
pares **ou** se um dos lados for constante (`den == 0`).

```kotlin
val pairs = xs.zip(ys).mapNotNull { (a, b) -> if (a != null && b != null) a to b else null }
if (pairs.size < 3) return null
// ... médias, somas de produtos e quadrados dos desvios ...
val den = sqrt(dx * dy)
return if (den == 0.0) null else num / den
```

> **Atenção**
> Correlação com `TOTAL` é **parcialmente tautológica** quando o total foi
> [derivado das doses](App-Arquitetura-Camada-de-Dados#total-derivado): o
> total agrega os três tipos. Por isso a tela de
> [Correlação](App-Referencia-Telas#correlação) sinaliza pares que envolvem o total e a
> leitura só destaca pares **entre tipos** (exclui o total).

## Ajuste linear

`Stats.linearFit(xs, ys): Pair<Double, Double>?` (`Stats.kt:79`) — reta de mínimos
quadrados `y = a + b·x`, devolvida como `(a, b)`. Nulo se X for constante
(`den == 0`) ou se houver menos de 3 pares. Usada pela
[Dispersão & regressão](App-Referencia-Telas#dispersão--regressão).

## Histograma por Sturges

`Stats.histogram(values): List<Bin>` (`Stats.kt:96`). Número de classes por
Sturges, limitado a `[5, 14]` para caber na largura de um telefone:

```kotlin
val k = (1 + 3.322 * kotlin.math.log10(v.size.toDouble())).roundToInt().coerceIn(5, 14)
```

- Se todos os valores são iguais (`lo == hi`), devolve uma única classe.
- A **última classe é fechada à direita** para não perder o máximo
  (`coerceIn(0, k - 1)`, `Stats.kt:106`).
- Cada `Bin` carrega `from`, `to`, `count`.

## Força da correlação

`Stats.strength(r): String` (`Stats.kt:117`) — rótulo verbal por faixa de `|r|`:

| `|r|` | Rótulo |
|---|---|
| `< 0,2` | desprezível |
| `< 0,4` | fraca |
| `< 0,6` | moderada |
| `< 0,8` | forte |
| `≥ 0,8` | muito forte |

> **Importante**
> As faixas são contíguas **de propósito**. Intervalos fechados (`0.0..0.19`,
> `0.2..0.39`, …) deixariam lacunas — um `r` de 0,194 não cairia em nenhuma e
> escorregaria para o `else`, sendo rotulado "muito forte". Não troque o `when`
> por `in a..b`.

## Custo computacional

Para o recorte de até 193 países, cada tela recalcula suas estatísticas a cada
emissão de estado. `summarize` é `O(n log n)` (ordenação); `pearson`/`linearFit`
são `O(n)` por par; a matriz de correlação faz 16 chamadas de `pearson`. O custo
é aceitável — ver [desempenho](App-Qualidade-Desempenho) para a análise e as
oportunidades de `remember`.

## Veja também

- [Camada de dados](App-Arquitetura-Camada-de-Dados)
- [Modelos e tipos](App-Referencia-Modelos-e-Tipos)
- [Referência de telas](App-Referencia-Telas)
- [Desempenho](App-Qualidade-Desempenho)
- [Estratégia de testes](App-Qualidade-Estrategia-de-Testes)
