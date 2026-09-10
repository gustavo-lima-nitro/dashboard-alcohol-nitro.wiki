# Dicionário de dados

_Area: dados · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

A base embutida `app/src/main/assets/drinks.csv`: colunas, tipos e domínio. É o
conhecido conjunto "drinks" da OMS (consumo por país), com 193 países.

## Sumário

- [Formato do arquivo](#formato-do-arquivo)
- [Colunas](#colunas)
- [Domínio e unidades](#domínio-e-unidades)
- [Como o app lê cada coluna](#como-o-app-lê-cada-coluna)
- [Continente não é coluna](#continente-não-é-coluna)

## Formato do arquivo

- Delimitador: vírgula (`,`) — mas o parser **descobre** o delimitador, aceitando
  também `;`, tab e `|` (ver [camada de dados](App-Arquitetura-Camada-de-Dados#o-parser-tolerante)).
- Codificação: UTF-8; BOM é tolerado.
- 1 linha de cabeçalho + 193 linhas de dados (194 linhas no total).
- Cabeçalho real:

  ```csv
  country,beer_servings,spirit_servings,wine_servings,total_litres_of_pure_alcohol
  Afghanistan,0,0,0,0.0
  Albania,89,132,54,4.9
  Andorra,245,138,312,12.4
  ```

## Colunas

| Coluna no CSV | Campo em `Country` | Tipo | Unidade |
|---|---|---|---|
| `country` | `name` | `String` | — |
| `beer_servings` | `beer` | `Double?` | doses/ano por pessoa |
| `spirit_servings` | `spirit` | `Double?` | doses/ano por pessoa |
| `wine_servings` | `wine` | `Double?` | doses/ano por pessoa |
| `total_litres_of_pure_alcohol` | `total` | `Double?` | litros de álcool puro/ano |

## Domínio e unidades

- **Doses (*servings*)** — contagem anual por pessoa; inteiros não negativos na
  base, modelados como `Double?` porque a base pode trazer `NA`.
- **Total** — litros de álcool puro por pessoa/ano, uma casa decimal.
- Valores conferidos na validação da versão 1.0.0 (registrada no `README.md` do
  projeto): máximo de total em **Belarus (14,4 L)**, média **4,72**, mediana
  **4,20**, `n = 193`; as contagens do histograma somam 193.

> **Nota**
> A base traz `0` (zero real, ex.: Afeganistão) e pode trazer `NA` (ausência).
> São coisas diferentes: zero é consumo nulo medido; `NA` é dado faltante. Ver
> [qualidade e validação](App-Dados-Qualidade-e-Validacao).

## Como o app lê cada coluna

A associação coluna→campo não é posicional: `detectColumns`
(`data/DrinksRepository.kt:68`) casa por regex e reserva índices. Pontos a
lembrar:

- `total` é casado **por último** para não roubar `beer_servings` (que contém
  "servings") — ver a explicação em
  [camada de dados](App-Arquitetura-Camada-de-Dados#detecção-de-colunas).
- Se a coluna de total faltasse, ela seria **derivada** das doses
  (`derivedTotal`, `DrinksRepository.kt:56`). Na base atual a coluna existe, então
  a derivação não é exercida em produção, mas o parser a mantém como rede de
  segurança.
- Números são convertidos por `toNum` (`DrinksRepository.kt:105`), que aceita as
  duas convenções decimais e mapeia `NA`/`-`/`—`/vazio para nulo.

## Continente não é coluna

A base **não** tem coluna de continente. Ele é derivado do nome do país por
`Gazetteer.continentOf` (`data/Gazetteer.kt:73`). Países cujo nome não casa caem
em `Continent.UNMAPPED` ("Sem mapeamento") — visível, nunca descartado. Detalhe em
[camada de dados](App-Arquitetura-Camada-de-Dados#de-para-de-continente).

## Veja também

- [Camada de dados](App-Arquitetura-Camada-de-Dados)
- [Qualidade e validação](App-Dados-Qualidade-e-Validacao)
- [Modelos e tipos](App-Referencia-Modelos-e-Tipos)
- [ADR-0003 — Base embutida sem rede](App-ADR-0003-base-embutida-sem-rede)
