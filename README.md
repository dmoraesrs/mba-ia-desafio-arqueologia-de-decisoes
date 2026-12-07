# Horalis: arqueologia de decisões

Entrega do desafio "Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA" (MBA Full Cycle, módulo Design Docs com IA). O enunciado original continua no histórico deste repositório, no commit `683762f` ([ver o enunciado](https://github.com/dmoraesrs/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md)).

O objetivo foi reconstruir, a partir do código, do histórico do git e dos rastros incompletos, as decisões arquiteturais da Horalis entre 2019 e 2025 e o retrato da arquitetura de hoje, sem inventar nada. Este README conta como a IA foi conduzida nesse trabalho.

## Como navegar a entrega

Ordem sugerida de leitura:

1. **[docs/adrs/README.md](docs/adrs/README.md):** índice das 16 ADRs, com linha do tempo, grafo Mermaid das relações, candidatos descartados pela regra dos 3 Es e lacunas conhecidas.
2. **[docs/adrs/](docs/adrs/):** as ADRs, de `ADR-001` a `ADR-016`, em ordem cronológica. Para entender a virada principal, leia em sequência a [ADR-002](docs/adrs/ADR-002-isolamento-por-schema-por-clinica.md), a [ADR-014](docs/adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas.md) e a [ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id.md).
3. **[docs/HLD.md](docs/HLD.md):** o sistema como está no HEAD, com links para as ADRs vigentes e a seção de riscos.
4. **[docs/c4/](docs/c4/):** `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers) e `horalis-c3.puml` (componentes da aplicação Laravel).

As fontes originais continuam intactas: código, `docs/ARQUITETURA.md`, `docs/postmortems/` e `contexto/`.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (modelo Claude Opus, no terminal) | Agente principal: leu os rastros, rodou `git log`, `git show --stat` e os diffs dos commits, leu o código do HEAD, propôs a lista de decisões, redigiu as ADRs, o índice, o HLD, os diagramas e este README, e executou as conferências abaixo. |
| **PlantUML** (imagem Docker oficial `plantuml/plantuml`, que empacota o `plantuml.jar`) | Não é IA: validou os três diagramas com o mesmo `-checkonly` do avaliador e gerou PNGs temporários para conferir o layout. |
| **Script de conferência em bash** (fora do repositório) | Não é IA: extrai todo hash e todo caminho citado entre crases nas ADRs e no HLD e confere com `git cat-file -e` e `git log main -- <caminho>`. Foi o principal detector de erro da IA. |

Os plugins de ADR e de C4 do curso não foram usados: o gerador de ADRs traduz os status e a marcação Needs Input e não cita commits, e o de C4 parte de um FDD que este repositório não tem. As regras de formato foram dadas diretamente nos prompts.

## Como o trabalho foi organizado

1. **Rastros primeiro.** Leitura de `contexto/LEIA-ME.md` (que avisa que o material é incompleto e que, em alguns casos, "ninguém lembra o motivo"), depois as duas atas, o e-mail da DPO, os dois canais do Slack, o `docs/ARQUITETURA.md` e o postmortem. Daí saiu uma lista de candidatos a decisão, com data e autor.
2. **Histórico do git.** `git log --reverse` completo (163 commits no base), cruzado com a lista de candidatos. Para cada candidato, `git show --stat` e o diff dos commits que o implementam, para saber o que de fato mudou e quando. Os commits não têm corpo de mensagem (só os reverts), então o "porquê" só pode vir dos rastros.
3. **Código do HEAD.** `docker-compose.yml`, rotas, kernels, middleware de tenant, models, comando e job de lembrete, canais, armazenamento de anexos e configs, para separar o que ainda existe do que foi substituído.
4. **Triagem pela regra dos 3 Es.** Cada candidato foi classificado em ADR ou não ADR. Dezesseis viraram ADR; onze foram para a lista de descartados do índice, cada um com evidência e justificativa.
5. **ADRs**, em ordem cronológica, cada uma com a data sustentada por commit ou rastro citado, relações nos dois lados de cada substituição e emenda, Needs Input onde a fonte cala e divergências registradas. Conferência por script e merge (PR #1).
6. **HLD e C4**, escritos a partir do código do HEAD, com a produção descrita só pelo que os rastros afirmam. O `-checkonly` rodou assim que os diagramas ficaram prontos e de novo depois de cada ajuste (PR #2).
7. **Este README** (PR #3) e a conferência final de cada critério de aceite.

## Prompts

O prompt de abertura da investigação, que fixou o formato e as regras de prova:

```text
Resolva o desafio "Arqueologia de Decisões" (Horalis). Leia o enunciado inteiro antes de
começar; os critérios de aceite dele mandam. Comece por contexto/LEIA-ME.md.

Entrega: ADRs MADR em docs/adrs/ (8 a 16, ADR-NNN-titulo-kebab.md, ordem cronológica, status
e data AAAA-MM-DD sustentados por commit hash + arquivo citados, relações com link, Needs Input
onde as fontes não respondem, divergências entre fontes registradas), índice com linha do tempo
+ grafo Mermaid + lista do que foi avaliado e não virou ADR, docs/HLD.md do sistema de hoje,
C4 níveis 1 a 3 em PlantUML em docs/c4/, README.md contando como a IA foi conduzida.

Só mexa nos caminhos que o enunciado permite. Nunca reescreva histórico. Nada inventado: toda
afirmação conferida contra código, git log ou rastros (contexto/, docs/ARQUITETURA.md,
docs/postmortems/).
```

As regras usadas para redigir cada ADR, aplicadas a cada candidato antes de escrever:

```text
Para a decisão <candidato>, com os commits <hashes> e os rastros <arquivos e datas>:
1. A data é a do primeiro registro da decisão nas fontes que esteja entre a discussão e o
   último commit que a implementa; cite na ADR o commit ou o rastro dessa data.
2. Opções consideradas e motivos só podem ser citações ou paráfrases de um rastro, com autor
   e data. Se nenhuma fonte disser por que, ou quais alternativas existiram, escreva
   "Needs Input:" e diga exatamente o que falta saber. Não preencha com o que soa razoável.
3. Se duas fontes discordarem sobre o motivo, abra "Divergências entre fontes", cite as duas
   e diga qual adotou e por quê (contemporaneidade, participação na decisão, coerência com
   o código).
4. Status pelo ciclo de vida do curso, em inglês. Superseded e amended aparecem nos dois
   lados do par; nos metadados, só relações de saída, com link.
5. Evidências: pelo menos um hash e um caminho que existam no histórico da main.
6. Opinião sobre a decisão e riscos enxergados vão para o HLD, não para a ADR.
```

E o pedido de conferência usado ao fim de cada parte:

```text
Confira item por item contra os critérios de aceite do enunciado: numeração sem buraco e em
ordem de data, status e data nos metadados, seções obrigatórias, todo hash com
git cat-file -e, todo caminho com git log main -- <caminho>, toda relação dos metadados com
seta no Mermaid e vice-versa, plantuml -checkonly com código 0, nenhum travessão.
Liste o que falhou antes de corrigir.
```

## Erros da IA que foram pegos

1. **Estado atual tirado de um rastro antigo.** No primeiro esboço, o ambiente de desenvolvimento tinha "MinIO como S3 local", porque é o que o Slack de 2021-08-10 diz e o que o commit `72295a3` instalou. A leitura do `docker-compose.yml` do HEAD mostrou a imagem S3Mock da Adobe, trocada em `23ac85a` (2025-07-08). Correção: o HLD e o C2 descrevem o S3Mock, e a [ADR-012](docs/adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md) registra a diferença em "Divergências entre fontes".
2. **Limpeza de código tratada como decisão.** A primeira lista de ADRs tinha uma "Remoção do canal de e-mail" (2023-12-05, `5b4aca3`) com Needs Input sobre o motivo. O diff de `ecca671` mostrou que o canal padrão já tinha passado de `email` para `sms` em 2020-03-16, e o de `16d93d2`, que a cadeia de 2023 é só `['whatsapp', 'sms']`: em 2023 o `EmailCanal` era código sem uso. Correção: a decisão real virou a substituição da [ADR-004](docs/adrs/ADR-004-lembretes-ao-paciente-por-e-mail.md) pela [ADR-008](docs/adrs/ADR-008-sms-via-twilio-como-canal-de-lembrete.md), e a remoção entrou na lista de descartados do índice (não evidente como decisão, não estrutural).
3. **Data da decisão copiada da ata.** A ADR do monólito saiu datada de 2019-04-02, dia do kickoff. O `git log` mostrou `c5c258b` (projeto Laravel) e `92b00f0` ("vamos de blade puro") em 2019-04-01, um dia antes da reunião que listava "criar o repositório" como próximo passo. Correção: data 2019-04-01 e a divergência registrada na [ADR-001](docs/adrs/ADR-001-monolito-laravel-com-blade.md).
4. **Caminhos que não existem.** O script de conferência reprovou o diretório de anexos em disco local dentro de storage/app (que nunca foi versionado), nomes de pacote entre crases (tymon jwt-auth, S3Mock da Adobe, sentry-laravel), que um avaliador lê como caminho, e o nome curto de uma migration. Correção: o texto passou a citar o disco `anexos` com `config/filesystems.php`, os pacotes sem formatação de código e a migration com o caminho completo; o script voltou a passar sem erro.
5. **Relação invertida nos metadados.** O rascunho escrevia relações de entrada como "a ADR-009 depends on esta ADR" dentro do campo Relações da ADR-001, o que uma leitura automática entende como a ADR-001 dependendo da 009. Correção: metadados só com relações de saída, além dos pares obrigatórios superseded by e amended by.
6. **C1 e C2 desalinhados.** O primeiro C1 tinha o Amazon S3 como sistema externo, enquanto o C2 o tratava como container da Horalis (como o RDS e o ElastiCache). Correção: o S3 saiu do C1 e ficou só como container no C2 e no C3.

## O que ficou como Needs Input

As fontes não respondem, entre outras coisas: por que a empresa saiu da VPS para a AWS e quem decidiu ([ADR-011](docs/adrs/ADR-011-migracao-da-vps-para-a-aws.md)); por que o plano de API GraphQL de 2019 foi abandonado ([ADR-009](docs/adrs/ADR-009-api-rest-versionada-na-url.md)); quais provedores de SMS e quais BSPs de WhatsApp foram comparados ([ADR-008](docs/adrs/ADR-008-sms-via-twilio-como-canal-de-lembrete.md), [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)); onde ficam as chaves de criptografia e se o RIPD foi atualizado ([ADR-014](docs/adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas.md), [ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id.md)). São perguntas para quem ainda está na empresa.
