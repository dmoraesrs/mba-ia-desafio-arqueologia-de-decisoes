# ADR-002: Isolamento de dados com um schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima, Juliana Prado, Helena Duarte, por orientação do advogado da empresa
- **Relações:** superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes, tratados pela LGPD como dados sensíveis. O advogado da empresa (Dr. Otávio) recomendou que os dados de cada clínica ficassem isolados uns dos outros "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra. O banco já era PostgreSQL, configurado pelo Rafael.

## Opções consideradas

1. **Um schema por clínica** no mesmo banco (`clinica_<slug>`), com as mesmas tabelas em cada schema.
2. **Banco único com coluna `clinica_id`** em cada tabela, filtrando por ela nas consultas.

## Decisão

Opção 1. O schema `public` guarda só `tenants` e `users`; cada clínica ganha um schema `clinica_<slug>` com profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos. O middleware `DefinirSchemaTenant` troca o `search_path` da conexão para `clinica_<slug>, public` a partir do usuário logado. As migrations das tabelas da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`; clínica nova é criada com `php artisan tenants:criar`.

A opção 2 foi descartada pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica. Com schemas separados, uma consulta esquecida não enxerga outra clínica" (ata do kickoff).

## Consequências

### Positivas

- Uma consulta sem filtro não alcança dados de outra clínica, que era o objetivo pedido pelo advogado (ata e `docs/ARQUITETURA.md`).
- A separação física serviu de proteção "de graça" que a DPO cita em 2022 ao avaliar a unificação (e-mail de 2022-05-03).

### Negativas

- Já na ata o Rafael registra a necessidade de rodar migrations em todos os schemas e de criar schema para cada clínica nova.
- Toda migration de tabela da clínica precisa ir para `database/migrations/tenant`; se for para a pasta normal, a tabela nasce só no `public` e a tela quebra (`docs/ARQUITETURA.md`).
- O tempo de deploy cresceu com o número de clínicas: cerca de 10 minutos com 60 clínicas em 2020 e 5h30 com 380 schemas no incidente de 2022-04-12, com estado misto entre schemas migrados e não migrados e erro 500 para as clínicas ainda não migradas (postmortem).
- A API do app precisou de cabeçalho `X-Clinica` para o middleware ajustar o `search_path` antes do Sanctum, porque os tokens ficavam no schema da clínica (Slack #arquitetura, 2021-02-18).
- Paliativos acumulados no comando: progresso (`6d40f5d`), seguir se um schema falhar (`827eee1`) e tempo por schema no log (`d2bbdab`, ação do postmortem).

## Ciclo de vida

Substituída pela [ADR-015](ADR-015-schema-unico-com-tenant-id.md), decidida em 2022-05-20. O código do schema por clínica foi removido em `827b1b7` (2022-06-28).

## Evidências

- Commits: `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica e `search_path` no middleware), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`), `6d40f5d`, `827eee1`, `d2bbdab`, `827b1b7` (remoção)
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `database/migrations/2019_05_06_140000_create_tenants_table.php`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), `docs/ARQUITETURA.md` (Banco de dados e clínicas), `contexto/slack/arquitetura.md` (2019-05-14, 2021-02-18), `docs/postmortems/2022-04-12-deploy-travado.md`
