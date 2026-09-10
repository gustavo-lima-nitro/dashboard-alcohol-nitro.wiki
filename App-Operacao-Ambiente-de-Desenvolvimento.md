# Ambiente de desenvolvimento

_Area: operacao · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

O que instalar para compilar e rodar o app.

## Sumário

- [Requisitos](#requisitos)
- [local.properties](#localproperties)
- [Abrindo no Android Studio](#abrindo-no-android-studio)
- [Primeira compilação](#primeira-compilação)

## Requisitos

| Ferramenta | Versão | Observação |
|---|---|---|
| JDK | **17** | O AGP 8.7 não roda em JDK 8 |
| Android SDK | Platform **35**, Build-Tools **35.0.0**, Platform-Tools | `compileSdk`/`targetSdk = 35` |
| Android Studio | Recente (compatível com AGP 8.7.3) | Opcional; o `gradlew` basta |
| Gradle | Via wrapper (`gradlew`) | Não instale Gradle global |

`minSdk = 24` (Android 7.0), então o app roda em aparelhos a partir dessa versão.

## local.properties

O arquivo `local.properties` (na raiz do projeto) aponta o SDK e **não é
versionado**. Formato:

```properties
sdk.dir=<caminho local do dev para o Android Sdk>
```

> **Importante**
> `local.properties` é específico da máquina e pode conter caminhos do
> desenvolvedor. Nunca copie o valor real dele para a documentação nem para
> qualquer lugar versionado — apenas o **nome** da propriedade, com valor
> mascarado. Ver [segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade).

## Abrindo no Android Studio

1. "Open" apontando para a raiz `app/` (onde está `settings.gradle.kts`).
2. Deixe o Studio sincronizar o Gradle; ele lê `gradle/libs.versions.toml`.
3. Garanta o JDK 17 em *Settings → Build Tools → Gradle → Gradle JDK*.
4. Selecione o SDK 35 no *SDK Manager* se ainda não estiver instalado.

Os `@Preview` de Compose (ver [estratégia de testes](App-Qualidade-Estrategia-de-Testes))
podem ser renderizados no painel de *Preview* — hoje o projeto não define
previews explícitos, o que é uma lacuna registrada em [estado](App-Meta-Estado-da-Documentacao).

## Primeira compilação

Com o SDK e o JDK no lugar:

```bash
./gradlew assembleDebug
```

Se aparecer `Unable to establish loopback connection` no Windows, ver o
[runbook correspondente](App-Operacao-Runbooks#unable-to-establish-loopback-connection).

## Veja também

- [Build e variantes](App-Operacao-Build-e-Variantes)
- [Runbooks](App-Operacao-Runbooks)
- [Segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade)
- [Hub da documentação](App-Home)
