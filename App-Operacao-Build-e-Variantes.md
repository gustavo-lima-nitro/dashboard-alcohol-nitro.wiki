# Build e variantes

_Area: operacao · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Como o app é compilado, as diferenças entre `debug` e `release`, ProGuard e
assinatura. Fonte: `app/build.gradle.kts`.

## Sumário

- [Configuração geral](#configuração-geral)
- [Variantes](#variantes)
- [Comandos](#comandos)
- [ProGuard / R8](#proguard--r8)
- [Assinatura](#assinatura)

## Configuração geral

| Chave | Valor |
|---|---|
| `namespace` / `applicationId` | `br.com.nitro.alcoholintel` |
| `compileSdk` / `targetSdk` | 35 |
| `minSdk` | 24 |
| `versionCode` / `versionName` | 1 / `1.0.0` |
| `resourceConfigurations` | `pt-rBR`, `en` |
| `sourceCompatibility` / `jvmTarget` | 17 |
| `buildFeatures.compose` | `true` |
| `packaging` | exclui `/META-INF/{AL2.0,LGPL2.1}` |

`resourceConfigurations += listOf("pt-rBR", "en")` limita os idiomas empacotados,
reduzindo o APK.

## Variantes

| Variante | `applicationId` | `isMinifyEnabled` | `isShrinkResources` | Assinatura |
|---|---|---|---|---|
| `debug` | `…alcoholintel.debug` (sufixo `.debug`) | `false` | — | chave de debug |
| `release` | `…alcoholintel` | `true` | `true` | **chave de debug** (ver abaixo) |

O sufixo `.debug` permite instalar debug e release lado a lado.

## Comandos

```bash
./gradlew assembleRelease      # APK de release em app/build/outputs/apk/release/
```

```bash
./gradlew assembleDebug        # variante de debug
```

```bash
./gradlew installRelease       # instala no aparelho conectado
```

```bash
./gradlew clean                # limpa os artefatos
```

O APK de release sai em `app/build/outputs/apk/release/app-release.apk`.

> **Nota**
> Este agente **não** executa build de release nem publica. Os comandos acima são
> para o desenvolvedor. `./gradlew` só é usado por este agente em tarefas de
> leitura/verificação, quando necessário.

## ProGuard / R8

O release liga `isMinifyEnabled` e `isShrinkResources` com
`proguard-android-optimize.txt` + `app/proguard-rules.pro`. As regras do projeto
são mínimas (`proguard-rules.pro`):

```
# O app não usa reflexão nem serialização; as regras padrão do AGP bastam.
# Mantemos os nomes das telas para que stack traces continuem legíveis.
-keepnames class br.com.nitro.alcoholintel.ui.screens.**
```

`-keepnames` preserva os nomes das telas para *stack traces* legíveis, sem impedir
o encolhimento. Como não há reflexão nem serialização, não são necessárias regras
`-keep` para os modelos.

## Assinatura

> **Atenção**
> A variante `release` é assinada com a **chave de debug de propósito**
> (`signingConfig = signingConfigs.getByName("debug")`, `app/build.gradle.kts:28`).
> Isso entrega um APK instalável sem exigir um keystore de release no repositório,
> mas um APK assim **não é publicável na Play Store** e não tem garantia de
> identidade de publicador.

Para publicar de verdade: crie um keystore fora do repositório, aponte-o por um
`keystore.properties` local (não versionado) e troque o `signingConfig` da
variante `release`. O `.gitignore` bloqueia `*.jks`, `*.keystore` e
`keystore.properties`. Ver [distribuição](App-Operacao-Distribuicao) e
[segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade).

## Veja também

- [Distribuição](App-Operacao-Distribuicao)
- [Runbooks](App-Operacao-Runbooks)
- [Segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade)
- [Ambiente de desenvolvimento](App-Operacao-Ambiente-de-Desenvolvimento)
