# ADR-011: Migração da VPS para serviços gerenciados na AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (o anúncio é do Rafael Lima)
- **Relações:** supersedes [ADR-003](ADR-003-hospedagem-em-vps-unica.md)

## Contexto e problema

Até 2021 a Horalis rodava numa VPS única ([ADR-003](ADR-003-hospedagem-em-vps-unica.md)). Em 2021-06-07 o Rafael registra no #arquitetura: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". O repositório mostra a preparação: em 2021-05-11 a aplicação passa a confiar no proxy do balanceador e a logar em `stderr` (`69b2887`); em 2021-06-08 o script de deploy da VPS sai do repositório (`cad4e26`); em 2021-06-15 o scheduler ganha contêiner próprio (`d93c79b`).

**Needs Input:** nenhuma fonte registra por que a empresa saiu da VPS, quando e por quem a migração foi decidida, nem a discussão que levou a ela. O LEIA-ME do `contexto/` avisa que há decisões que "aparecem só depois de tomadas".

## Opções consideradas

1. **AWS com serviços gerenciados** (RDS para o PostgreSQL, ElastiCache para o Redis, aplicação e worker em contêineres).

**Needs Input:** as fontes não registram alternativas (outra nuvem, VPS maior, PaaS). Também não registram se o SQS foi reavaliado na chegada à AWS, como o Rafael tinha dito em 2020 ("se um dia a gente for pra lá a gente revê", [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)); o Redis foi mantido.

## Decisão

Produção na AWS com PostgreSQL no RDS, Redis no ElastiCache, aplicação e worker em contêineres e scheduler em contêiner próprio. O postmortem de 2022 descreve o estado resultante: uma instância de RDS, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, ElastiCache para fila e sessões, Sentry para erros e deploy por pipeline.

## Consequências

### Positivas

- Permitiu subir uma segunda instância da aplicação atrás do balanceador (2021-08-09), o que por sua vez expôs o estado local em disco e motivou a [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e a [ADR-013](ADR-013-sessoes-no-redis.md).
- O banco gerenciado tem criptografia de disco ativada (e-mail da DPO, 2022-05-03).
- Deploy por pipeline no lugar do script manual na VPS (postmortem).

### Negativas

- O limite de conexões do RDS virou preocupação e pesou contra a opção de um banco por clínica em 2022 (ata de 2022-05-20).
- Manutenções do RDS exigem janela com indisponibilidade (Slack #arquitetura, 2024-02-07).
- A infraestrutura da AWS não está descrita no repositório: não há IaC nem a definição da pipeline; o que se sabe dela vem dos rastros.

## Evidências

- Commits: `69b2887` (configuração para rodar atrás do load balancer), `cad4e26` (remove script de deploy da VPS), `d93c79b` (scheduler em contêiner próprio), `3f8c39d` (rota de health check)
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `.env.example`, `docker-compose.yml`, `scripts/deploy.sh` (removido em `cad4e26`)
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2021-06-07, 2021-08-10, 2024-02-07), `docs/postmortems/2022-04-12-deploy-travado.md` (Contexto da infraestrutura), `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`
