# Distribuição

_Area: operacao · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

Como o APK chega ao aparelho. Hoje o app é distribuído **fora da Play Store**, por
APK direto.

## Sumário

- [Geração do artefato](#geração-do-artefato)
- [Instalação manual](#instalação-manual)
- [Caminho para publicação na loja](#caminho-para-publicação-na-loja)

## Geração do artefato

- APK de release: `./gradlew assembleRelease` →
  `app/build/outputs/apk/release/app-release.apk`.
- O projeto não configura, hoje, a tarefa de **AAB** (`bundleRelease`) nem um
  fluxo de Play Store — coerente com a distribuição por APK direto. Gerar um AAB
  exigiria um keystore de release próprio (ver
  [build e variantes](App-Operacao-Build-e-Variantes#assinatura)).

## Instalação manual

1. Transfira `app-release.apk` para o aparelho.
2. Abra o arquivo; o Android pedirá para permitir "instalar de fontes
   desconhecidas" — esperado para um APK fora da loja.
3. Requer **Android 7.0 (API 24)** ou superior.

> **Nota**
> Como a variante release é assinada com a chave de debug, atualizações só
> instalam por cima se a assinatura bater. Trocar para um keystore de release no
> futuro invalida atualizações sobre os APKs de debug já instalados.

## Caminho para publicação na loja

Para publicar na Play Store, seria necessário:

1. Criar um keystore de release **fora** do repositório.
2. Apontá-lo por um `keystore.properties` local (não versionado; bloqueado pelo
   `.gitignore`).
3. Trocar o `signingConfig` da variante `release` para esse keystore.
4. Gerar um **AAB** (`bundleRelease`) e subir no Play Console.
5. Revisar a política de privacidade — o app é 100% local e não coleta dados, o
   que simplifica a declaração de Data Safety (ver
   [segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade)).

Esse caminho está **fora do escopo automatizado** deste agente, que nunca faz
build de release nem publica.

## Veja também

- [Build e variantes](App-Operacao-Build-e-Variantes)
- [Segurança e privacidade](App-Qualidade-Seguranca-e-Privacidade)
- [Runbooks](App-Operacao-Runbooks)
