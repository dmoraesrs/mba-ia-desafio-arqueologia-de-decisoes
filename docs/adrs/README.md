# Decisões arquiteturais da Horalis (2019 a 2025)

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). Cada ADR segue o MADR, com status do ciclo de vida (Proposed, Accepted, Rejected, Deprecated, Superseded), data da decisão em AAAA-MM-DD e as evidências (commits e arquivos) que a sustentam. O que as fontes não respondem está marcado como **Needs Input**.

## Linha do tempo

| Nº | Data | Título | Status |
|----|------|--------|--------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | 2019-04-01 | Monólito Laravel com telas Blade renderizadas no servidor | Accepted |
| [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md) | 2019-04-02 | Isolamento de dados com um schema PostgreSQL por clínica | Superseded por ADR-015 |
| [ADR-003](ADR-003-hospedagem-em-vps-unica.md) | 2019-04-02 | Hospedagem em uma VPS única | Superseded por ADR-011 |
| [ADR-004](ADR-004-lembretes-ao-paciente-por-e-mail.md) | 2019-04-02 | Lembrete de consulta ao paciente por e-mail | Superseded por ADR-008 |
| [ADR-005](ADR-005-envio-sincrono-de-lembretes-pelo-cron.md) | 2019-06-04 | Envio síncrono dos lembretes por comando agendado no cron | Superseded por ADR-006 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md) | 2020-02-12 | Fila no Redis com worker dedicado para os lembretes | Accepted |
| [ADR-007](ADR-007-interface-canal-lembrete.md) | 2020-03-10 | Interface CanalLembrete para desacoplar o job do canal de envio | Accepted |
| [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md) | 2020-03-10 | SMS via Twilio como canal dos lembretes | Accepted (amended by ADR-016) |
| [ADR-009](ADR-009-api-rest-versionada-na-url.md) | 2021-02-17 | API REST para o app do paciente, versionada na URL e dentro do monólito | Accepted |
| [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md) | 2021-02-17 | Autenticação do app com tokens opacos do Laravel Sanctum | Accepted |
| [ADR-011](ADR-011-migracao-da-vps-para-a-aws.md) | 2021-06-07 | Migração da VPS para serviços gerenciados na AWS | Accepted |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | 2021-08-10 | Anexos no S3 com download por URL pré-assinada | Accepted |
| [ADR-013](ADR-013-sessoes-no-redis.md) | 2021-08-10 | Sessões do painel no Redis | Accepted |
| [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md) | 2022-05-04 | Criptografia em nível de campo para CPF e notas clínicas, com hash do CPF para busca | Accepted |
| [ADR-015](ADR-015-schema-unico-com-tenant-id.md) | 2022-05-20 | Schema único com coluna tenant_id e escopo global na aplicação | Accepted |
| [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) | 2023-09-12 | WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS | Accepted |

Leitura por fases:

- **2019, MVP:** stack (001), isolamento por clínica (002), hospedagem (003) e lembretes por e-mail disparados pelo cron (004, 005).
- **2020, lembretes em escala:** fila (006), canais plugáveis (007) e SMS (008).
- **2021, app do paciente e nuvem:** API (009, 010), AWS (011) e aplicação sem estado local para rodar em várias instâncias (012, 013).
- **2022, depois do incidente de deploy:** criptografia de campos (014) como condição para o schema único (015).
- **2023, canal principal:** WhatsApp com fallback para SMS (016).

## Grafo de relações

Cada seta corresponde a uma relação declarada nos metadados das ADRs (uma seta por par). As ADRs substituídas aparecem com borda tracejada.

```mermaid
flowchart LR
    ADR001["ADR-001 Monólito Laravel e Blade"]
    ADR002["ADR-002 Schema por clínica"]
    ADR003["ADR-003 VPS única"]
    ADR004["ADR-004 Lembrete por e-mail"]
    ADR005["ADR-005 Envio síncrono no cron"]
    ADR006["ADR-006 Fila Redis e worker"]
    ADR007["ADR-007 Interface CanalLembrete"]
    ADR008["ADR-008 SMS via Twilio"]
    ADR009["ADR-009 API REST /api/v1"]
    ADR010["ADR-010 Sanctum"]
    ADR011["ADR-011 Migração para a AWS"]
    ADR012["ADR-012 Anexos no S3"]
    ADR013["ADR-013 Sessões no Redis"]
    ADR014["ADR-014 Criptografia de campos"]
    ADR015["ADR-015 Schema único com tenant_id"]
    ADR016["ADR-016 WhatsApp com fallback"]

    ADR015 -- supersedes --> ADR002
    ADR011 -- supersedes --> ADR003
    ADR008 -- supersedes --> ADR004
    ADR006 -- supersedes --> ADR005
    ADR016 -- amends --> ADR008
    ADR007 -- depends on --> ADR006
    ADR008 -- depends on --> ADR007
    ADR016 -- depends on --> ADR007
    ADR009 -- depends on --> ADR001
    ADR010 -- depends on --> ADR009
    ADR012 -- depends on --> ADR011
    ADR013 -- depends on --> ADR011
    ADR013 -- depends on --> ADR006
    ADR015 -- depends on --> ADR014
    ADR010 -. relates to .- ADR015
    ADR012 -. relates to .- ADR013

    classDef superseded stroke-dasharray: 5 5,color:#666
    class ADR002,ADR003,ADR004,ADR005 superseded
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. Uma decisão só vira ADR se for **estrutural** (muda a forma do sistema, não um detalhe de código ou de ferramenta), **evidente** (há prova de que foi decidida, em commit ou rastro) e **estável** (vigorou tempo suficiente para moldar o sistema).

| Candidato | Evidência | Por que ficou de fora |
|-----------|-----------|-----------------------|
| Troca do php-cs-fixer pelo Pint e commit de formatação em massa | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | Evidente e estável, mas **não estrutural**: é ferramenta de formatação de código, não muda componente, dado nem integração. O mesmo vale para a adoção do php-cs-fixer em `d747518` (2019). |
| Busca de pacientes com Laravel Scout e Meilisearch | `a08461f`, `0494bd3`, `8629f57` e os reverts `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Não estável**: foi um teste com prazo de duas semanas ("é teste. duas semanas e a gente decide"), revertido por completo três semanas depois. Nada ficou no código; o sistema continua com a busca no banco. |
| Upgrades de framework e de PHP (Laravel 6, 8, 9 e 10) e versionamento do `composer.lock` | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | **Não estrutural**: manutenção dentro da stack decidida na [ADR-001](ADR-001-monolito-laravel-com-blade.md); "a api não mudou nada pra fora", "só dependência". |
| Atualização de versões do Postgres e do Redis no compose | `ea99585`, `3962b4f`, `c83bd4a`; `contexto/slack/arquitetura.md` (2024-02-07) | **Não estrutural**: troca de versão sem mudança de papel dos componentes, que já têm ADR ([ADR-002](ADR-002-isolamento-por-schema-por-clinica.md), [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)). |
| Ajuste de `$timeout`, `$tries` e `$backoff` do job e do worker | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Não estrutural**: parametrização operacional da fila da [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md); registrada lá como consequência. |
| Correção dos lembretes saindo 3 horas adiantados | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | **Não é decisão**: é correção de bug introduzido na reescrita da unificação; registrada como consequência negativa da [ADR-015](ADR-015-schema-unico-com-tenant-id.md). |
| Remoção do `EmailCanal` e do mailhog | `5b4aca3`, `9ca4b39` | **Não evidente como decisão** e **não estrutural**: o e-mail já tinha deixado de ser o canal em 2020 ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)) e saiu da cadeia em 2023 ([ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)); os commits apagam código sem uso, sem discussão nas fontes. |
| Microsserviço de agenda em 2020 e API GraphQL para o app | `docs/ARQUITETURA.md` (Próximos passos), `fd9a487`, `dd800dc` | **Não evidente nem estável**: intenção escrita em 2019 que nunca chegou ao código; a API real é REST ([ADR-009](ADR-009-api-rest-versionada-na-url.md)) e a agenda segue no monólito. |
| Evento de mudança de status com listeners (log e lista de espera) | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não estrutural**: padrão de código interno do Laravel dentro do monólito, sem novo componente nem integração. |
| Extração da disponibilidade para um serviço | `e3b2252`, `8cd4f7d` | **Não estrutural**: refatoração local de código, sem mudança de arquitetura. |
| Regras de processo de deploy (não publicar na sexta, janela após as 20h, congelamento de fim de ano) | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2022-12-15), `contexto/slack/geral.md` (2024-12-13), `docs/postmortems/2022-04-12-deploy-travado.md` | **Não estrutural**: são regras de processo da equipe, não decisões sobre a forma do sistema. |

## Lacunas conhecidas

- **PostgreSQL como banco.** A ata do kickoff só diz "Banco: Postgres (o Rafael já deixou configurado)". A escolha aparece como contexto da [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md), que depende dos schemas do Postgres; não há discussão nem alternativas para sustentar uma ADR própria.
- **Por que sair da VPS.** Fica como Needs Input na [ADR-011](ADR-011-migracao-da-vps-para-a-aws.md).

## Como ler uma ADR

Metadados no topo (status, data, decisores, relações com link), depois contexto, opções consideradas, decisão, consequências positivas e negativas, divergências entre fontes quando houver, Needs Input e evidências (commits, arquivos e rastros).
