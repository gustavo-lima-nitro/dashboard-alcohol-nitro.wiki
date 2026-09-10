# Navegação

_Area: arquitetura · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Como o usuário anda entre as nove telas. A navegação é **lateral**, não
empilhada: a gaveta (menu hambúrguer) troca de tela sem construir uma pilha de
retorno profunda.

## Sumário

- [Peças](#peças)
- [Destinos](#destinos)
- [Grafo de navegação](#grafo-de-navegação)
- [Regra de pilha](#regra-de-pilha)
- [Transições](#transições)
- [Barra superior e gaveta](#barra-superior-e-gaveta)

## Peças

| Peça | Arquivo | Papel |
|---|---|---|
| `Destination` (enum) | `app/src/main/java/br/com/nitro/alcoholintel/ui/Destinations.kt:20` | Uma entrada de menu por insight |
| `NitroApp` | `.../ui/NitroApp.kt:66` | `ModalNavigationDrawer` + `Scaffold` + `NavHost` |
| `NitroNavHost` | `.../ui/NitroApp.kt:123` | Registro de rotas e transições |
| `NitroDrawerSheet` | `.../ui/NitroDrawer.kt:73` | Conteúdo da gaveta |

## Destinos

Definidos em `Destinations.kt`. A ordem do enum é a ordem da gaveta.

| Rota | Título | Subtítulo | Ícone |
|---|---|---|---|
| `overview` | Visão geral | KPIs do recorte | `SpaceDashboard` |
| `ranking` | Ranking | Países por consumo | `Leaderboard` |
| `continents` | Perfil por continente | Média, dispersão e mix | `Public` |
| `distribution` | Distribuição | Histograma e quartis | `ShowChart` |
| `correlation` | Correlação | Matriz de Pearson | `GridOn` |
| `scatter` | Dispersão & regressão | Dois tipos, uma reta | `BubbleChart` |
| `insights` | Insights automáticos | Leituras do recorte | `Insights` |
| `data` | Base filtrada | Tabela e busca | `TableRows` |
| `filters` | Filtros | Métrica e continentes | `Tune` |

- `Destination.start = OVERVIEW` — tela inicial (`Destinations.kt:82`).
- `Destination.fromRoute(route)` resolve a rota atual de volta ao enum; rota
  desconhecida cai em `start` (`Destinations.kt:83`).
- Na gaveta, `FILTERS` é separado dos demais por um divisor e pelo rótulo
  "RECORTE" — os oito primeiros são "INSIGHTS", o último é o controle de recorte
  (`NitroDrawer.kt:110`).

## Grafo de navegação

Qualquer tela alcança qualquer outra pela gaveta — o grafo é uma estrela em
torno do menu.

```mermaid
flowchart LR
    subgraph Gaveta
      D{{Menu hambúrguer}}
    end
    D --> OV[overview]
    D --> RK[ranking]
    D --> CT[continents]
    D --> DS[distribution]
    D --> CR[correlation]
    D --> SC[scatter]
    D --> IN[insights]
    D --> DT[data]
    D --> FT[filters]
    OV -. abre .-> D
    RK -. abre .-> D
    CT -. abre .-> D
    DS -. abre .-> D
    CR -. abre .-> D
    SC -. abre .-> D
    IN -. abre .-> D
    DT -. abre .-> D
    FT -. abre .-> D
```

## Regra de pilha

A gaveta é navegação lateral, não empilhamento. Ao navegar
(`NitroApp.kt:84`):

```kotlin
navController.navigate(d.route) {
    // Uma só entrada por destino: a gaveta e navegacao
    // lateral, nao empilhamento.
    popUpTo(Destination.start.route) {
        inclusive = d == Destination.start
    }
    launchSingleTop = true
}
```

- `popUpTo(start)` remonta a pilha até a tela inicial, evitando acúmulo.
- `inclusive = d == Destination.start` remove também a inicial só quando o destino
  **é** a inicial (evita duplicá-la).
- `launchSingleTop = true` garante uma única instância no topo.

> **Nota**
> Como consequência, o botão "voltar" do sistema tende a levar à Visão geral e
> então a sair do app, em vez de percorrer o histórico de telas visitadas — o
> comportamento esperado para navegação por menu.

## Transições

Registradas em `NitroNavHost` (`NitroApp.kt:127`). Todas usam a curva
`NitroEase` (`theme/Theme.kt:46`), a mesma `cubic-bezier(.22,.61,.36,1)` do
painel web:

| Transição | Efeito |
|---|---|
| `enterTransition` | Desliza da direita (`SlideDirection.Start`, offset `it/7`) + `fadeIn` |
| `exitTransition` | `fadeOut` de 200 ms |
| `popEnterTransition` | Desliza da esquerda (`-it/8`) + `fadeIn` |
| `popExitTransition` | Desliza para a direita (`it/8`) + `fadeOut` |

## Barra superior e gaveta

- `NitroTopBar` (`NitroApp.kt:166`) mostra hambúrguer à esquerda, título/subtítulo
  ao centro e a marca `NitroMark` à direita. O botão tem
  `contentDescription = "Abrir menu de insights"`.
- `NitroDrawerSheet` (`NitroDrawer.kt:73`) desenha a marca, a badge de "N países
  no recorte", a lista de itens em cascata e o rodapé "Processamento 100% local".
- Cada item da gaveta entra com fade + deslize escalonado pelo índice
  (`delayMillis = index * 45`) — ver [design system](App-Arquitetura-Design-System) e
  [componentes](App-Referencia-Componentes).

## Veja também

- [Visão geral de arquitetura](App-Arquitetura-Visao-Geral)
- [Referência de telas](App-Referencia-Telas)
- [Design system](App-Arquitetura-Design-System)
- [Gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado)
