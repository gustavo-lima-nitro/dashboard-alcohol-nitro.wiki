# Gerenciamento de estado

_Area: arquitetura · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

O coração do app. Todo o estado vive em **um único** `StateFlow<DashboardState>`
dentro de `DashboardViewModel` — o equivalente ao objeto `S` do painel web.

## Sumário

- [O modelo de estado](#o-modelo-de-estado)
- [Campos derivados](#campos-derivados)
- [O ViewModel](#o-viewmodel)
- [Ciclo de carregamento](#ciclo-de-carregamento)
- [Global versus local](#global-versus-local)
- [O recorte vazio](#o-recorte-vazio)

## O modelo de estado

`DashboardState` é uma `data class` imutável
(`app/src/main/java/br/com/nitro/alcoholintel/DashboardViewModel.kt:23`):

| Campo | Tipo | Padrão | Papel |
|---|---|---|---|
| `loading` | `Boolean` | `true` | Verdadeiro até a base carregar |
| `all` | `List<Country>` | `[]` | Base completa (193 países) |
| `metric` | `Metric` | `TOTAL` | Tipo de bebida ativo (global) |
| `selectedContinents` | `Set<Continent>` | `∅` | Recorte de continentes (global) |
| `scatterX` | `Metric` | `BEER` | Eixo X da dispersão |
| `scatterY` | `Metric` | `WINE` | Eixo Y da dispersão |
| `error` | `String?` | `null` | Mensagem se a leitura falhar |

> **Nota**
> `selectedContinents` começa **vazio** no construtor, mas é preenchido com
> todos os continentes presentes assim que a base carrega (ver
> [ciclo de carregamento](#ciclo-de-carregamento)). O vazio inicial nunca é
> visível ao usuário porque `loading` é `true` até lá.

## Campos derivados

Dois `val` computados evitam guardar estado redundante:

```kotlin
val availableContinents: List<Continent>
    get() {
        val present = all.map { it.continent }.toSet()
        return (Continent.real + Continent.UNMAPPED).filter { it in present }
    }

val filtered: List<Country>
    get() = all.filter { it.continent in selectedContinents }
```

- `availableContinents` (`DashboardViewModel.kt:34`) — continentes realmente
  presentes na base, na ordem canônica; `UNMAPPED` só entra se povoado.
- `filtered` (`DashboardViewModel.kt:44`) — **o recorte**. Toda tela parte daqui.

## O ViewModel

`DashboardViewModel` é um `AndroidViewModel` (precisa do `Application` para abrir
o asset). Expõe um `StateFlow` somente-leitura e cinco métodos de mutação, todos
via `MutableStateFlow.update { … }`:

| Método | Linha | Efeito |
|---|---|---|
| `setMetric(m)` | `DashboardViewModel.kt:76` | Troca a métrica global |
| `toggleContinent(c)` | `DashboardViewModel.kt:78` | Adiciona/remove um continente do recorte |
| `selectAllContinents()` | `DashboardViewModel.kt:84` | Volta a marcar todos os disponíveis |
| `setScatterX(m)` | `DashboardViewModel.kt:88` | Eixo X da dispersão |
| `setScatterY(m)` | `DashboardViewModel.kt:90` | Eixo Y da dispersão |

## Ciclo de carregamento

```mermaid
stateDiagram-v2
    [*] --> Carregando: init { viewModelScope.launch }
    Carregando --> Pronto: DrinksRepository.load OK<br/>(Dispatchers.IO)<br/>selectedContinents = todos
    Carregando --> Erro: Exception
    Pronto --> Pronto: setMetric / toggleContinent /<br/>selectAll / setScatterX/Y
    Erro --> [*]
    note right of Carregando
        loading = true
        UI mostra NitroLoading
    end note
    note right of Pronto
        loading = false
        UI mostra a tela ativa
    end note
    note right of Erro
        error != null
        UI mostra ErrorState
    end note
```

No `init` (`DashboardViewModel.kt:53`), a leitura roda em `Dispatchers.IO` e, no
sucesso, marca `selectedContinents = rows.map { it.continent }.toSet()` — a regra
"tudo selecionado por padrão", herdada do dashboard. No erro, `error` recebe a
mensagem e a UI mostra `ErrorState`.

`NitroApp` escolhe o que renderizar a partir desses três estados
(`NitroApp.kt:111`): `loading` → `NitroLoading`; `error != null` → `ErrorState`;
senão → `NitroNavHost`.

## Global versus local

Nem todo estado é global. A regra:

| Estado | Escopo | Onde vive |
|---|---|---|
| Métrica ativa | **Global** | `DashboardState.metric` |
| Continentes do recorte | **Global** | `DashboardState.selectedContinents` |
| Eixos da dispersão | **Global** | `DashboardState.scatterX/Y` |
| Ordenação e "TOP N" do ranking | Local à tela | `remember { mutableStateOf }` em `RankingScreen` |
| Busca e coluna de ordenação da base | Local à tela | `remember` em `DataScreen` |
| Linha expandida na base | Local à tela | `remember` em `DataScreen` |

> **Dica**
> A regra prática: se a escolha deve **refletir em outras telas**, é global e vai
> no `DashboardState`. Se só faz sentido dentro de uma tela, é `remember` local.
> Ver o uso em [referência de telas](App-Referencia-Telas).

## O recorte vazio

Desmarcar todos os continentes deixa `selectedContinents` vazio, logo `filtered`
vazio. Isso é **estado legítimo**, não erro — cada painel mostra
`EmptyNote("Sem dados no filtro atual.")` em vez de quebrar. Ver a decisão em
[ADR-0002](App-ADR-0002-estado-unico-global) e o tratamento em
[qualidade e validação](App-Dados-Qualidade-e-Validacao).

## Veja também

- [Visão geral de arquitetura](App-Arquitetura-Visao-Geral)
- [Camada de dados](App-Arquitetura-Camada-de-Dados)
- [Referência de telas](App-Referencia-Telas)
- [ADR-0002 — Estado único global](App-ADR-0002-estado-unico-global)
- [Qualidade e validação](App-Dados-Qualidade-e-Validacao)
