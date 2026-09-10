# Documentação — Nitro Alcohol Intelligence (Android)

_Area: hub · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Documentação técnica do **aplicativo Android** da Nitro Alcohol Intelligence — a
contraparte móvel do painel web `Dashboards/index.html` do projeto irmão
`Dashboards_alcohol`. Público-alvo: a equipe de engenharia da Nitro.

- **Stack:** Kotlin · Jetpack Compose · Material 3 · Gradle KTS
- **Pacote:** `br.com.nitro.alcoholintel`
- **minSdk 24 · targetSdk 35 · compileSdk 35 · JDK 17**
- **Versão documentada:** `1.0.0` (`versionCode = 1`)
- **Processamento 100% local:** nenhuma chamada de rede, nenhum dado sai do aparelho.

> **Nota**
> Toda a documentação está em pt-BR e vive **apenas** dentro de `Documentacao/`.
> O código-fonte é a fonte de verdade; quando esta documentação divergir do
> código, o código vence e a divergência deve ser registrada em
> [estado](App-Meta-Estado-da-Documentacao).

## Mapa da documentação

### 00 · Visão geral
| Página | Conteúdo |
|---|---|
| [Contexto e escopo](App-Contexto-e-Escopo) | O que é o app, para quem, fronteiras do sistema |
| [Paridade com o site](App-Paridade-com-o-Site) | O que é igual e o que difere de `Dashboards_alcohol` |
| [Glossário](App-Glossario) | Termos de negócio, Android e estatística |

### 01 · Arquitetura
| Página | Conteúdo |
|---|---|
| [Visão geral](App-Arquitetura-Visao-Geral) | Módulos Gradle, camadas, diagrama de componentes |
| [Navegação](App-Arquitetura-Navegacao) | Grafo de telas, rotas, gaveta, transições |
| [Gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado) | Estado global (métrica, continentes) e escopo |
| [Camada de dados](App-Arquitetura-Camada-de-Dados) | Leitura de `assets/drinks.csv`, parsing, modelos |
| [Design system](App-Arquitetura-Design-System) | Tokens de cor, tipografia Poppins, Material 3 |
| [ADRs](App-ADRs) | Registro de decisões de arquitetura |

### 02 · Referência
| Página | Conteúdo |
|---|---|
| [Índice de símbolos](App-Referencia-Indice-de-Simbolos) | Símbolo → arquivo:linha |
| [Telas](App-Referencia-Telas) | Uma seção por tela, com contrato de entrada/saída |
| [Componentes](App-Referencia-Componentes) | Composables reutilizáveis (cartões, gráficos, tabelas) |
| [Modelos e tipos](App-Referencia-Modelos-e-Tipos) | Data classes, enums, sealed types |
| [Estatística](App-Referencia-Estatistica) | Soma, média, mediana, desvio, Pearson, Sturges, regressão |

### 03 · Dados
| Página | Conteúdo |
|---|---|
| [Dicionário de dados](App-Dados-Dicionario-de-Dados) | `drinks.csv` embutido: colunas, tipos, domínio |
| [Qualidade e validação](App-Dados-Qualidade-e-Validacao) | Casos degenerados (filtro vazio, país sem dado) |

### 04 · Operação
| Página | Conteúdo |
|---|---|
| [Ambiente de desenvolvimento](App-Operacao-Ambiente-de-Desenvolvimento) | JDK, Android Studio, SDK, `local.properties` |
| [Build e variantes](App-Operacao-Build-e-Variantes) | `gradlew`, debug/release, ProGuard, assinatura |
| [Distribuição](App-Operacao-Distribuicao) | Geração de APK/AAB e caminho de publicação |
| [Runbooks](App-Operacao-Runbooks) | Sintoma → diagnóstico → ação |

### 05 · Qualidade
| Página | Conteúdo |
|---|---|
| [Estratégia de testes](App-Qualidade-Estrategia-de-Testes) | Unidade, instrumentado, previews de Compose |
| [Segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade) | Zero rede, LGPD, permissões, segredos, ProGuard |
| [Acessibilidade](App-Qualidade-Acessibilidade) | Contraste, semântica, TalkBack, tamanhos de fonte |
| [Desempenho](App-Qualidade-Desempenho) | Recomposição, custo de parsing e de gráficos |

### _meta
| Página | Conteúdo |
|---|---|
| [Estado](App-Meta-Estado-da-Documentacao) | Estado documentado, cobertura, lacunas e backlog |
| [Histórico de execuções](App-Meta-Historico-de-Execucoes) | Uma linha por execução do agente |
| [Convenções de documentação](App-Meta-Convencoes-de-Documentacao) | Estilo, formatação, como referenciar código |

## Como navegar

O código está em `app/src/main/java/br/com/nitro/alcoholintel/`, organizado em
três blocos: a **raiz** (`MainActivity`, `DashboardViewModel`), a **camada de
dados** (`data/`) e a **camada de UI** (`ui/`, com `components/`, `screens/` e
`theme/`). Se você é novo no projeto, leia nesta ordem:

1. [Contexto e escopo](App-Contexto-e-Escopo) — o quê e por quê
2. [Visão geral de arquitetura](App-Arquitetura-Visao-Geral) — como as peças se encaixam
3. [Gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado) — o coração do app
4. [Navegação](App-Arquitetura-Navegacao) — como o usuário anda entre telas
5. [Telas](App-Referencia-Telas) — o que cada tela responde

## Veja também

- [Contexto e escopo](App-Contexto-e-Escopo)
- [Visão geral de arquitetura](App-Arquitetura-Visao-Geral)
- [Estado da documentação](App-Meta-Estado-da-Documentacao)
- [Convenções de documentação](App-Meta-Convencoes-de-Documentacao)
