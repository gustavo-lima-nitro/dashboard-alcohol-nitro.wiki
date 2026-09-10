# Segurança e privacidade

_Area: qualidade · Atualizado em: 2026-09-10 · Commit base: sem-git · Responsavel: agente documentador-app_

O app tem uma superfície de risco pequena por construção: sem rede, sem
autenticação, sem dado pessoal. Esta página registra as garantias e os pontos de
atenção.

## Sumário

- [Garantias atuais](#garantias-atuais)
- [Permissões](#permissões)
- [Dados e LGPD](#dados-e-lgpd)
- [Backup e extração](#backup-e-extração)
- [Segredos e keystore](#segredos-e-keystore)
- [ProGuard](#proguard)
- [Achados e riscos](#achados-e-riscos)

## Garantias atuais

> **Importante**
> **Nenhuma chamada de rede. Nenhum dado sai do aparelho.** A base viaja embutida
> em `assets/drinks.csv` e é lida uma única vez, localmente
> ([ADR-0003](App-ADR-0003-base-embutida-sem-rede)). Não há
> SDK de analytics, crash reporting ou publicidade. Se qualquer uma dessas coisas
> mudar, esta página e a garantia acima devem ser revistas na mesma alteração.

## Permissões

O `AndroidManifest.xml` **não declara nenhuma permissão** — em particular, não
declara `INTERNET`. Isso é verificável e é a base técnica da garantia "sem rede":
sem a permissão, o app não consegue abrir socket, mesmo que algum código tentasse.

| Permissão | Declarada? |
|---|---|
| `INTERNET` | Não |
| `ACCESS_NETWORK_STATE` | Não |
| Localização, contatos, armazenamento, câmera etc. | Não |

## Dados e LGPD

- O app **não coleta, não processa e não transmite** dados pessoais. A base é
  agregada por país (consumo médio), sem qualquer PII.
- Não há login, perfil, identificador de usuário nem telemetria.
- Consequência prática de LGPD: não há titular de dado pessoal envolvido no
  funcionamento do app; a declaração de privacidade para uma eventual publicação é
  mínima (ver [distribuição](App-Operacao-Distribuicao)).

## Backup e extração

O manifesto habilita `allowBackup="true"` com regras próprias:

- `android:fullBackupContent="@xml/backup_rules"`
- `android:dataExtractionRules="@xml/data_extraction_rules"`

Como o app não persiste dados do usuário (nenhuma preferência é salva — ver
[gerenciamento de estado](App-Arquitetura-Gerenciamento-de-Estado)), o
backup não carrega informação sensível. Ainda assim, vale revisar essas regras
XML se algum dia o app passar a persistir estado.

## Segredos e keystore

> **Atenção**
> Nunca copie para esta documentação senhas, tokens, chaves, keystores, o
> conteúdo de `local.properties` ou qualquer PII. Documente apenas o **nome** da
> propriedade, com valor mascarado — por exemplo `sdk.dir=<caminho local do dev>`.

- `local.properties` existe na raiz e é específico da máquina; **não versionado**.
- O `.gitignore` bloqueia `*.jks`, `*.keystore` e `keystore.properties` — keystore
  é chave privada e não pode entrar no repositório.
- A variante `release` é assinada com a **chave de debug** de propósito (ver
  [build e variantes](App-Operacao-Build-e-Variantes#assinatura)); para
  publicar de verdade, use um keystore de release fora do repositório.

## ProGuard

O release liga R8 (`isMinifyEnabled`, `isShrinkResources`). As regras
(`app/proguard-rules.pro`) apenas preservam os nomes das telas para *stack traces*
legíveis; não há `-keep` amplo, o que mantém o encolhimento efetivo. Como não há
reflexão nem serialização, o risco de quebra por ofuscação é baixo.

## Achados e riscos

Nenhum segredo foi encontrado versionado **no projeto do app** nesta varredura.
Pontos de atenção registrados:

| Achado | Severidade | Encaminhamento |
|---|---|---|
| Release assinado com chave de debug | Média | Intencional; trocar por keystore próprio antes de publicar |
| Sem testes automatizados dos parsers/estatísticas | Média | Backlog em [estado](App-Meta-Estado-da-Documentacao) |
| CSV malformado com colunas plausíveis pode gerar números errados em silêncio | Baixa/Média | [Qualidade e validação](App-Dados-Qualidade-e-Validacao) |

> **Nota**
> O projeto **irmão** `../Dashboards_alcohol` contém arquivos `.env` e integração
> de servidor — mas ele é de **leitura apenas** para este agente e tem escopo,
> segurança e ciclo próprios. Qualquer avaliação de segredos daquele projeto é
> responsabilidade da documentação dele, não desta. Aqui apenas registramos que
> **não** herdamos segredos dele: o app não lê `.env` nem faz rede.

## Veja também

- [ADR-0003 — Base embutida sem rede](App-ADR-0003-base-embutida-sem-rede)
- [Build e variantes](App-Operacao-Build-e-Variantes)
- [Qualidade e validação](App-Dados-Qualidade-e-Validacao)
- [Contexto e escopo](App-Contexto-e-Escopo)
