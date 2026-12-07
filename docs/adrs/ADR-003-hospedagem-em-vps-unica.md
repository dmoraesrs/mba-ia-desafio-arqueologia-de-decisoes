# ADR-003: Hospedagem em uma VPS única

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima
- **Relações:** superseded by [ADR-011](ADR-011-migracao-da-vps-para-a-aws.md)

## Contexto e problema

O MVP precisava de um lugar para rodar em produção até julho de 2019. A ata do kickoff registra, entre "outros pontos de stack": "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups", e "Envio de e-mail: SMTP do provedor da VPS por enquanto".

## Opções consideradas

1. **Uma VPS única** com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor.

**Needs Input:** as fontes não registram outras opções avaliadas (nuvem gerenciada, PaaS, mais de um servidor) nem o motivo da escolha da VPS ou do provedor. A ata só registra o fato, sem discussão.

## Decisão

Opção 1. Segundo o `docs/ARQUITETURA.md`, produção roda numa única VPS com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, backup diário do banco feito pelo provedor e deploy com `scripts/deploy.sh`. O cron do servidor chama `schedule:run` a cada minuto (`scripts/crontab`). Em 2020 o worker da fila passou a rodar na mesma VPS, sob supervisor (`scripts/supervisor/horalis-worker.conf`).

## Consequências

### Positivas

- Uma pessoa operava todo o ambiente com um script de deploy de 20 linhas (`48fa4b5`).

### Negativas

- Recursos compartilhados no mesmo servidor: o Postgres "já fica apertado na VPS de tarde" e o SMTP da VPS "fica lento de tarde" (Slack #arquitetura, 2020-02-11 e 2020-02-12), o que pesou contra a fila em banco na [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md).
- Dumps antigos levaram o disco a 85% em 2020-05-06; a limpeza dependia do Rafael (Slack #arquitetura).
- **Needs Input:** não há registro de por que a VPS deixou de servir; ver a [ADR-011](ADR-011-migracao-da-vps-para-a-aws.md).

## Ciclo de vida

Substituída pela migração para a AWS ([ADR-011](ADR-011-migracao-da-vps-para-a-aws.md)), concluída na primeira semana de junho de 2021. O script de deploy, o crontab e a configuração do supervisor saíram do repositório em `cad4e26` (2021-06-08).

## Evidências

- Commits: `48fa4b5` (script de deploy na VPS), `e4cf1d5` (worker sob supervisor), `cad4e26` (remove script de deploy da VPS)
- Arquivos: `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `docs/ARQUITETURA.md` (Infraestrutura), `contexto/slack/arquitetura.md` (2020-02-11, 2020-02-12, 2020-05-06, 2021-06-07)
