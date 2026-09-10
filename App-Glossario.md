# Glossário

_Area: visao-geral · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Termos de negócio, Android/Compose e estatística usados no app e nesta
documentação. Ordenado por grupo.

## Sumário

- [Negócio e domínio](#negócio-e-domínio)
- [Android e Jetpack Compose](#android-e-jetpack-compose)
- [Estatística](#estatística)

## Negócio e domínio

| Termo | Significado |
|---|---|
| **Recorte** | Subconjunto da base após aplicar o filtro de continentes. É o `filtered` do estado. |
| **Métrica** | Tipo de bebida em análise: Total, Cerveja, Destilados ou Vinho — `Metric` em `data/Metrics.kt`. |
| **Total de álcool puro** | Litros de álcool puro por pessoa/ano; a métrica `TOTAL`, unidade `L`. |
| **Doses (*servings*)** | Unidade de cerveja, destilados e vinho na base — contagem anual por pessoa. |
| **Continente** | Região geográfica derivada do nome do país via `Gazetteer`. Inclui o bucket `UNMAPPED`. |
| **Sem mapeamento** | Bucket `Continent.UNMAPPED` — país cujo nome não casou no de-para. Visível, nunca descartado. |
| **KPI** | Indicador-chave: soma, média, mediana, máximo, mínimo, desvio padrão, contagem. |

## Android e Jetpack Compose

| Termo | Significado |
|---|---|
| **Composable** | Função anotada com `@Composable` que descreve um pedaço de UI. |
| **Recomposição** | Reexecução de um composable quando um estado que ele lê muda. Ver [desempenho](App-Qualidade-Desempenho). |
| **`State` / `StateFlow`** | Fonte de verdade observável. O app usa um `StateFlow<DashboardState>` único. |
| **`ViewModel`** | Retém estado através de mudanças de configuração. Aqui, `DashboardViewModel` (um `AndroidViewModel`). |
| **`NavHost` / rota** | Grafo de navegação do Compose; cada tela tem uma `route` (string). Ver [navegação](App-Arquitetura-Navegacao). |
| **`Modifier`** | Cadeia de ajustes de layout/decoração aplicada a um composable. |
| **`Canvas` / `DrawScope`** | API de desenho imediato usada nos gráficos e no fundo. |
| **`assets/`** | Arquivos empacotados crus no APK, lidos por `AssetManager`. Onde vive o CSV. |
| **AGP** | Android Gradle Plugin (versão 8.7.3). |
| **ProGuard / R8** | Encolhimento e ofuscação no build de release. Ver [build e variantes](App-Operacao-Build-e-Variantes). |
| **Edge-to-edge** | Desenhar atrás das barras do sistema; ligado em `MainActivity`. |

## Estatística

| Termo | Significado |
|---|---|
| **Média** | Soma dividida por `n`, ignorando nulos. |
| **Mediana / quartis** | Quantis 0,5 / 0,25 / 0,75 por **interpolação linear** sobre a lista ordenada. |
| **Desvio padrão amostral** | Raiz da variância com denominador `n − 1`; zero quando `n == 1`. |
| **CV** | Coeficiente de variação: desvio padrão sobre média, em %. Nulo quando a média é zero. |
| **IQR** | Amplitude interquartil: `q3 − q1`. |
| **Pearson (r)** | Correlação linear entre dois tipos, sobre pares onde ambos existem; nulo se `< 3` pares ou um lado constante. |
| **R²** | Coeficiente de determinação: `r²`. Fração da variação de Y explicada por X. |
| **Sturges** | Regra para o número de classes do histograma: `k = 1 + 3,322·log₁₀(n)`, aqui limitado a `[5, 14]`. |
| **Mínimos quadrados** | Reta `y = a + b·x` que minimiza o erro quadrático; nula se X for constante. |
| **Assimetria** | Aqui, comparação média × mediana: média acima da mediana ⇒ cauda longa à direita. |

O detalhe de cada cálculo, com assinatura e linha, está em
[estatística](App-Referencia-Estatistica).

## Veja também

- [Contexto e escopo](App-Contexto-e-Escopo)
- [Estatística](App-Referencia-Estatistica)
- [Modelos e tipos](App-Referencia-Modelos-e-Tipos)
- [Hub da documentação](App-Home)
