# ADR-0002 — Geometria hand-rolled (sem biblioteca de mapa)

_Area: arquitetura · Atualizado em: 2026-09-10 · Commit base: 94260d7 · Responsavel: agente documentador-site_

- **Status**: Aceito
- **Data**: 2026-09-10 (documentado; decisão anterior ao registro)

## Contexto

O dashboard precisa de um mapa-múndi coroplético, mas a restrição de zero
dependência (ver [ADR-0001](Web-ADR-0001-single-file-zero-dependencia)) proíbe
D3-geo, Leaflet ou similar.

## Decisão

Implementar a cartografia à mão: TopoJSON quantizado inline (`const WORLD`),
`topoDecode()` para expandir os arcos delta-encoded, `equalEarth()` como projeção
de área equivalente em forma fechada e `fixAntimeridian()` para anéis que cruzam
os ±180°. Os paths são pré-computados uma vez em `MAP_PATHS`.

## Alternativas consideradas

- **D3-geo + topojson-client**: robusto e testado, mas viola o zero-dependência.
- **Imagem raster do mapa**: sem interatividade nem coroplético por dado.

## Consequências

- ✅ Zero dependência mantida; controle total da projeção e do desempenho.
- ✅ `MAP_PATHS` computado uma vez no load (não a cada render).
- ⚠️ Código geométrico não trivial: quem mexer precisa entender arcos reversos
  (`~i`), a correção de antimeridiano e o `#mapClip`. Ver
  [estatística e geometria](Web-Referencia-Estatistica#geometria-e-projeção).
- ⚠️ Atlas 110m: ~29 microestados sem polígono (limitação intencional).

## Veja também

- [Índice de ADRs](Web-ADRs)
- [Estatística e geometria](Web-Referencia-Estatistica)
- [Desempenho](Web-Qualidade-Desempenho)
