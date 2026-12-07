# ADR-006: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:** supersedes [ADR-005](ADR-005-envio-sincrono-de-lembretes-pelo-cron.md)

## Contexto e problema

Em fevereiro de 2020 a Clínica Movimento reclamou de lembretes duplicados e triplicados. O `lembretes:enviar` levava 14 minutos com o envio síncrono e se sobrepunha à execução seguinte do cron ([ADR-005](ADR-005-envio-sincrono-de-lembretes-pelo-cron.md)). Colocar só `withoutOverlapping` no schedule resolveria a duplicação, mas a execução seguinte seria pulada e os lembretes atrasariam: "resolve a duplicação, não o tempo" (Juliana). A decisão foi "tirar o envio de dentro do comando, e o withoutOverlapping entra junto" (Rafael).

## Opções consideradas

1. **Só `withoutOverlapping`:** descartada como solução isolada, porque atrasa os lembretes.
2. **Fila com driver `database`:** a mais fácil, só a tabela `jobs`. Descartada porque o worker faria polling e lock na tabela o tempo todo, pesando no Postgres, "que já fica apertado na VPS de tarde", e havia a dúvida de em qual schema a tabela ficaria.
3. **Amazon SQS:** descartada porque a empresa não estava na AWS; "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael).
4. **Redis com worker em contêiner separado:** escolhida; "redis eu topo, é leve" (Juliana).

## Decisão

Redis e worker dedicado. O comando vira `lembretes:enfileirar`: só seleciona o que precisa sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá". O schedule ganha `withoutOverlapping` e uma trava no cache por agendamento impede despachar o mesmo lembrete duas vezes. O worker roda em contêiner próprio, reiniciado pelo supervisor.

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos e não houve mais reclamação de duplicados (Slack #arquitetura, 2020-02-17 e 2020-02-18).
- Jobs que falham ficam no Redis e podem ser reprocessados com `queue:retry`, o que foi usado no incidente de 2022-04-12 (postmortem).
- A fila separou o envio do canal e abriu espaço para a [ADR-007](ADR-007-interface-canal-lembrete.md).

### Negativas

- Mais um componente de infraestrutura (Redis) e mais um processo (worker) para operar.
- Ajuste fino de tempo virou fonte de problema: em 2024-03-11, com o Twilio instável, o worker (timeout de 60 s) matava o job (timeout de 120 s) que voltava para a fila e às vezes reenviava o SMS; o ajuste de `$timeout`, `$tries` e `$backoff` veio em `83763e2` (Slack #arquitetura, 2024-03-12).
- Em deploys com migration o worker precisa ser pausado para não acumular falhas (postmortem de 2022).

## Needs Input

Na migração para a AWS ([ADR-011](ADR-011-migracao-da-vps-para-a-aws.md)) o Redis foi mantido como ElastiCache. As fontes não registram se o SQS foi reavaliado, como o Rafael tinha sugerido em 2020.

## Evidências

- Commits: `e4cf1d5` (redis e worker no docker-compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `6252025` (tabela de failed jobs), `8142e75` (evita lembrete duplicado na fila), `83763e2` (timeout, tries e backoff)
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`, `scripts/supervisor/horalis-worker.conf`
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18, 2024-03-12), `docs/postmortems/2022-04-12-deploy-travado.md`
