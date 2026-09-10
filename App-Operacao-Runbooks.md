# Runbooks

_Area: operacao · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Sintoma → causa provável → ação. Problemas conhecidos de build e execução.

## Sumário

- [Unable to establish loopback connection](#unable-to-establish-loopback-connection)
- [Falha de build por JDK errado](#falha-de-build-por-jdk-errado)
- [SDK 35 ausente](#sdk-35-ausente)
- ["Não foi possível ler a base"](#não-foi-possível-ler-a-base)
- [Continentes demais em "Sem mapeamento"](#continentes-demais-em-sem-mapeamento)

## Unable to establish loopback connection

| | |
|---|---|
| **Sintoma** | No Windows, o build falha com `Unable to establish loopback connection` / `Invalid argument: connect`. |
| **Causa provável** | O nome do usuário força um caminho 8.3 em `TEMP` (ex.: `C:\Users\EXT~1.GUS\AppData\Local\Temp`); o socket AF_UNIX que o `Selector.open()` do JDK usa falha, e o daemon do Gradle não sobe. |
| **Ação** | Aponte o temp para um caminho longo antes de buildar. |

```powershell
$env:TMP = "C:\build-tmp"; $env:TEMP = $env:TMP
./gradlew assembleRelease
```

## Falha de build por JDK errado

| | |
|---|---|
| **Sintoma** | Erros do AGP logo no início do build, ou mensagem sobre versão de bytecode. |
| **Causa provável** | JDK 8 (ou < 17) no `Gradle JDK`. O AGP 8.7 exige JDK 17. |
| **Ação** | Configure o Gradle JDK para 17 (*Settings → Build Tools → Gradle*), ou aponte `JAVA_HOME` para um JDK 17. |

## SDK 35 ausente

| | |
|---|---|
| **Sintoma** | `Failed to find target with hash string 'android-35'` ou build-tools ausentes. |
| **Causa provável** | Platform 35 / Build-Tools 35.0.0 não instalados. |
| **Ação** | Instale-os no *SDK Manager* e confirme o `sdk.dir` em `local.properties`. |

## "Não foi possível ler a base"

| | |
|---|---|
| **Sintoma** | O app abre e mostra a tela `ErrorState` "NÃO FOI POSSÍVEL LER A BASE". |
| **Causa provável** | `assets/drinks.csv` ausente, vazio ou corrompido; exceção em `DrinksRepository.load` (`data/DrinksRepository.kt:16`). |
| **Ação** | Verifique se `app/src/main/assets/drinks.csv` existe e tem cabeçalho + linhas. O `catch` do `init` (`DashboardViewModel.kt:68`) guarda a mensagem em `state.error`. Como o parser é tolerante, quase todo CSV plausível carrega; suspeite de arquivo faltando no merge de assets. |

## Continentes demais em "Sem mapeamento"

| | |
|---|---|
| **Sintoma** | A tela de Filtros mostra uma contagem alta em "Sem mapeamento de continente". |
| **Causa provável** | A base ganhou grafias de país que o `Gazetteer` não conhece. |
| **Ação** | Acrescente as grafias novas em `data/Gazetteer.kt` (bloco `raw`, `Gazetteer.kt:14`). Como toda chave passa por `norm`, basta uma grafia por variação real. Ver [camada de dados](App-Arquitetura-Camada-de-Dados#de-para-de-continente). |

> **Dica**
> A contagem de "Sem mapeamento" é um teste de fumaça barato de integridade do
> de-para: rode o app após trocar a base e olhe a tela de Filtros.

## Veja também

- [Build e variantes](App-Operacao-Build-e-Variantes)
- [Ambiente de desenvolvimento](App-Operacao-Ambiente-de-Desenvolvimento)
- [Qualidade e validação](App-Dados-Qualidade-e-Validacao)
- [Camada de dados](App-Arquitetura-Camada-de-Dados)
