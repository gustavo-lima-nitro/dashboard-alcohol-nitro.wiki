# Camada de dados

_Area: arquitetura · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Como o app lê `assets/drinks.csv`, faz o *parsing* tolerante, mapeia países a
continentes e materializa os modelos. Tudo em `data/`, tudo em `object`s sem
estado.

## Sumário

- [Peças](#peças)
- [Sequência de carregamento](#sequência-de-carregamento)
- [O parser tolerante](#o-parser-tolerante)
- [Detecção de colunas](#detecção-de-colunas)
- [Conversão numérica](#conversão-numérica)
- [De-para de continente](#de-para-de-continente)
- [Total derivado](#total-derivado)

## Peças

| Peça | Arquivo | Papel |
|---|---|---|
| `DrinksRepository` | `app/src/main/java/br/com/nitro/alcoholintel/data/DrinksRepository.kt:12` | Lê e faz o *parsing* do CSV |
| `Gazetteer` | `.../data/Gazetteer.kt:12` | País → continente |
| `Country` | `.../data/Country.kt:7` | Uma linha da base |
| `Stats` | `.../data/Stats.kt:26` | Estatísticas ([página própria](App-Referencia-Estatistica)) |

## Sequência de carregamento

```mermaid
sequenceDiagram
    participant VM as DashboardViewModel.init
    participant IO as Dispatchers.IO
    participant Repo as DrinksRepository
    participant AM as AssetManager
    participant Gaz as Gazetteer
    VM->>IO: launch { withContext(IO) }
    IO->>Repo: load(context)
    Repo->>AM: assets.open("drinks.csv")
    AM-->>Repo: texto cru
    Repo->>Repo: parse(text)
    Note over Repo: remove BOM, split de linhas,<br/>sniff do delimitador, header
    loop cada linha de dados
        Repo->>Repo: splitRow + toNum
        Repo->>Gaz: continentOf(name)
        Gaz-->>Repo: Continent
        Repo->>Repo: total ?: derivedTotal(...)
    end
    Repo-->>VM: List<Country>
    VM->>VM: state.copy(loading=false, all=rows,<br/>selectedContinents=todos)
```

## O parser tolerante

`DrinksRepository.parse` (`DrinksRepository.kt:21`) foi feito deliberadamente
tolerante, como o do dashboard. Passos:

1. Remove BOM (`﻿`) do início.
2. Quebra em linhas por `\r\n | \n | \r`, descartando linhas em branco.
3. **Descobre o delimitador** com `sniff` (`DrinksRepository.kt:61`): entre
   `, ; \t |`, escolhe o mais frequente no cabeçalho.
4. Normaliza o cabeçalho (`trim().lowercase()`) e detecta as colunas.
5. Para cada linha: divide em células respeitando aspas, converte números,
   resolve o continente e monta o `Country`. Linha sem nome é descartada.

`splitRow` (`DrinksRepository.kt:85`) é um leitor de CSV que entende aspas com
escape `""`:

```kotlin
quoted && c == '"' && i + 1 < line.length && line[i + 1] == '"' -> { cur.append('"'); i++ }
c == '"' -> quoted = !quoted
c == delim && !quoted -> { out += cur.toString(); cur.setLength(0) }
else -> cur.append(c)
```

## Detecção de colunas

`detectColumns` (`DrinksRepository.kt:68`) casa cada coluna por regex, marcando
índices já usados para não reaproveitar:

| Chave | Regex (resumo) |
|---|---|
| `country` | `country\|pais\|país\|nation\|nome` |
| `beer` | `beer\|cerveja\|bier` |
| `spirit` | `spirit\|destilad\|liquor\|licor\|liqueur` |
| `wine` | `wine\|vinho\|vin_` |
| `total` | `(total.*(lit\|alcohol))\|(pure.*alcohol)\|(litr)\|(total_?alcohol)` |

> **Atenção**
> `total` é casado **por último**, de propósito. A coluna de cerveja
> (`beer_servings`) também contém a palavra "servings"; se `total` fosse casado
> antes, roubaria a coluna de cerveja. A ordem da lista de padrões é significativa
> — não reordene sem entender isso.

O dicionário completo da base real está em
[dicionário de dados](App-Dados-Dicionario-de-Dados).

## Conversão numérica

`toNum` (`DrinksRepository.kt:105`) aceita as duas convenções decimais e trata
ausências como **nulo, nunca zero**:

- `NA`, `n/a`, `null`, `nan`, `-`, `—`, `–` e vazio ⇒ `null`.
- Remove tudo que não for `0-9 . , - + e E`.
- Decide o separador decimal pela **última** vírgula versus último ponto:
  `1.234,5` → `1234.5`; `1,234.5` → `1234.5`.

> **Importante**
> A distinção nulo × zero é semântica. Um país com `NA` em vinho **não** é um
> país que consome zero vinho; é um país sem dado. Todas as estatísticas
> descartam nulos (ver [estatística](App-Referencia-Estatistica)), e o
> tratamento de casos-limite está em
> [qualidade e validação](App-Dados-Qualidade-e-Validacao).

## De-para de continente

`Gazetteer` (`Gazetteer.kt:12`) porta o `CONT_RAW` do dashboard. A base não traz
coluna de continente, então o mapa vive no código.

- `raw` lista os nomes de país por continente, com grafias alternativas
  ("USA", "United States of America", "United States"; "Russian Federation",
  "Russia") — `Gazetteer.kt:14`.
- `index` normaliza toda chave por `norm` e vira um `Map<String, Continent>`.
- `continentOf(country)` (`Gazetteer.kt:73`) devolve o continente ou
  `Continent.UNMAPPED` se não casar — bucket **visível**, nunca descartado.
- `norm(s)` (`Gazetteer.kt:80`) remove diacríticos (NFD + remoção de marcas),
  troca `&`→`and`, expande `St.`→`saint` e colapsa pontuação em espaço.

```kotlin
fun norm(s: String): String = Normalizer
    .normalize(s, Normalizer.Form.NFD)
    .replace(Regex("""\p{Mn}+"""), "")
    .lowercase()
    .replace("&", " and ")
    .replace(Regex("""\bst\.?\b"""), "saint")
    .replace(Regex("[^a-z0-9]+"), " ")
    .trim()
```

A mesma `norm` é reusada pela busca da [Base filtrada](App-Referencia-Telas#base-filtrada),
para que "São" e "Sao" encontrem o mesmo país.

## Total derivado

Se a coluna de total estiver ausente, `derivedTotal` (`DrinksRepository.kt:56`)
a calcula a partir das doses, em litros de álcool puro aproximados pela OMS:

| Bebida | Litros de álcool puro por dose |
|---|---|
| Cerveja | 0,0133 |
| Destilados | 0,0166 |
| Vinho | 0,0149 |

Se as três doses forem nulas, o total derivado também é nulo. Ver a implicação
estatística (correlação parcialmente tautológica com o total) em
[referência de estatística](App-Referencia-Estatistica) e na tela de
[Correlação](App-Referencia-Telas#correlação).

## Veja também

- [Visão geral de arquitetura](App-Arquitetura-Visao-Geral)
- [Modelos e tipos](App-Referencia-Modelos-e-Tipos)
- [Dicionário de dados](App-Dados-Dicionario-de-Dados)
- [Qualidade e validação](App-Dados-Qualidade-e-Validacao)
- [Estatística](App-Referencia-Estatistica)
