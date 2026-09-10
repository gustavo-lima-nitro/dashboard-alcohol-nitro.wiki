# Estado da documentação

_Area: meta · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Estado documentado, cobertura por área, lacunas conhecidas e backlog priorizado
para a próxima execução.

## Sumário

- [Estado documentado](#estado-documentado)
- [Cobertura por área](#cobertura-por-área)
- [Lacunas conhecidas](#lacunas-conhecidas)
- [Dívida de documentação](#dívida-de-documentação)
- [Backlog priorizado](#backlog-priorizado)

## Estado documentado

- **Data:** 2026-09-10
- **Modo da execução:** A (primeira execução — árvore criada do zero)
- **Versão do app:** `1.0.0` (`versionCode = 1`)
- **Base de código:** 28 arquivos Kotlin em
  `app/src/main/java/br/com/nitro/alcoholintel/`, sem git (`commit_base = sem-git`).
- **CSV:** `assets/drinks.csv`, 193 países (194 linhas com cabeçalho).
- **Cobertura:** todas as áreas da árvore do playbook foram criadas e preenchidas.

## Cobertura por área

| Área | Páginas | Situação |
|---|---|---|
| 00 · Visão geral | contexto, paridade, glossário | Completo |
| 01 · Arquitetura | visão geral, navegação, estado, dados, design system | Completo |
| 01 · ADRs | índice + 6 ADRs | Completo (decisões vigentes documentadas) |
| 02 · Referência | símbolos, telas, componentes, modelos, estatística | Completo |
| 03 · Dados | dicionário, qualidade | Completo |
| 04 · Operação | ambiente, build, distribuição, runbooks | Completo |
| 05 · Qualidade | testes, segurança, acessibilidade, desempenho | Completo |
| _meta | estado, histórico, convenções | Completo |

Todos os 28 arquivos Kotlin foram lidos integralmente e referenciados por
`arquivo.kt:linha` em pelo menos uma página. Foram criadas 34 páginas Markdown, e
os 280 links relativos entre elas foram validados (nenhum quebrado).

## Lacunas conhecidas

Lacunas **no projeto** (não na documentação), que a documentação registra
honestamente:

1. **Sem testes automatizados** — nenhum `src/test` ou `src/androidTest`. Parsers
   e estatísticas (funções puras) ficam sem rede de segurança.
   Ver [estratégia de testes](App-Qualidade-Estrategia-de-Testes).
2. **Sem `@Preview` de Compose** — apesar da dependência de `ui-tooling-preview`.
3. **`OverviewScreen` sem memoização** — recalcula estatísticas no corpo do
   composable. Ver [desempenho](App-Qualidade-Desempenho).
4. **Rampa do coroplético órfã no código** — `Ramp`/`rampColor` existem mas não
   são usadas por nenhuma tela (resíduo da decisão de não portar o mapa,
   [ADR-0005](App-ADR-0005-sem-mapa-coropletico)).
5. **CSV malformado silencioso** — um arquivo com colunas plausíveis mas trocadas
   passaria pelo parser tolerante sem erro. Ver
   [qualidade e validação](App-Dados-Qualidade-e-Validacao).

## Dívida de documentação

- Não há previews reais para ilustrar componentes com imagem; a documentação usa
  apenas assinaturas e diagramas Mermaid (adequado, mas capturas ajudariam).
- Os números de linha referenciados são válidos para a versão 1.0.0 **sem git**;
  como não há `commit_base`, qualquer edição de código pode deslocá-los. A próxima
  execução deve reconferir uma amostra de `arquivo.kt:linha`.

## Backlog priorizado

Para a próxima sexta-feira (≥ 3 itens, sempre):

1. **[Alta] Reconferir referências `arquivo.kt:linha`.** Sem git, linhas podem ter
   deslocado. Validar uma amostra por página e corrigir.
2. **[Alta] Adicionar diagrama de árvore de composição** (composables aninhados a
   partir de `NitroApp` → `Scaffold` → `NavHost` → tela → painéis) em
   [navegação](App-Arquitetura-Navegacao) ou [componentes](App-Referencia-Componentes).
3. **[Média] Aprofundar ciclo de vida e recomposição** em
   [desempenho](App-Qualidade-Desempenho): medir/estimar recomposições por
   interação e documentar o efeito de `collectAsStateWithLifecycle`.
4. **[Média] Tabela de parâmetros completa de cada composable** com todos os
   valores padrão em [componentes](App-Referencia-Componentes) (hoje cobre os
   principais; faltam auxiliares como `OrbitAccent`, `PulseDot`).
5. **[Média] Documentar as regras XML** `backup_rules.xml` e
   `data_extraction_rules.xml` em [segurança](App-Qualidade-Seguranca-e-Privacidade#backup-e-extração).
6. **[Baixa] Glossário e índice de símbolos** — acrescentar sinônimos e verificar
   se todo símbolo público está no [índice](App-Referencia-Indice-de-Simbolos).
7. **[Baixa] Registrar a marca desenhada** (`NitroMark`, geometria do arco/curva)
   com um diagrama em [design system](App-Arquitetura-Design-System).

Se, na próxima execução, **não houver novidade no código** (Modo B), escolher de 2
a 4 itens deste backlog e executá-los — aprofundar é obrigação, não opção.

## Veja também

- [Histórico de execuções](App-Meta-Historico-de-Execucoes)
- [Convenções de documentação](App-Meta-Convencoes-de-Documentacao)
- [Hub da documentação](App-Home)
