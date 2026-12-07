# ADR-005: Envio síncrono dos lembretes por comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Rafael Lima, Juliana Prado
- **Relações:** superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)

## Contexto e problema

O lembrete por e-mail ([ADR-004](ADR-004-lembretes-ao-paciente-por-e-mail.md)) precisava ser disparado automaticamente. A ata do kickoff já previa "Lembretes: comando agendado no cron (detalhes com a Juliana)". Em junho de 2019 eram três clínicas.

## Opções consideradas

1. **Comando agendado que seleciona os agendamentos e envia cada e-mail na hora, de forma síncrona.**

**Needs Input:** as fontes não registram alternativas avaliadas em 2019 (fila, envio assíncrono). O único motivo registrado é o volume: "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, Slack #arquitetura, 2019-06-03).

## Decisão

O comando `php artisan lembretes:enviar`, agendado em `app/Console/Kernel.php` para rodar a cada 10 minutos, passa por todas as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora pelo SMTP do `.env` e grava `lembrete_enviado_em`. O cron do servidor chama `schedule:run` a cada minuto (`scripts/crontab`, `48fa4b5`).

## Consequências

### Positivas

- Implementação curta, sem infraestrutura além do cron e do SMTP: com três clínicas o comando rodava em cerca de 20 segundos (Juliana, Slack #arquitetura, 2020-02-11).

### Negativas

- O tempo de execução cresceu com o número de clínicas. Em 2020-02-10 o comando levou 14 minutos; como o cron dispara a cada 10, a execução seguinte começava antes da anterior acabar e as duas pegavam os mesmos agendamentos, gerando lembretes duplicados e triplicados (Slack #arquitetura, 2020-02-11).
- Cada e-mail abria uma conexão SMTP e o SMTP da VPS ficava lento à tarde.

## Divergências entre fontes

A mensagem de 2019-06-03 no Slack é da Juliana ("lembrete por e-mail pronto"), mas o commit `2187466` está em nome do Rafael. A divergência é só de autoria e não muda a decisão; registro para não atribuir a implementação a uma pessoa só.

## Ciclo de vida

Substituída pela [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md): em `d79772d` (2020-02-17) o `lembretes:enviar` vira `lembretes:enfileirar` e o envio sai do comando.

## Evidências

- Commits: `2187466` (lembrete de consulta por e-mail), `48fa4b5` (crontab na VPS), `136dc02` (testes do comando de lembrete), `4115d91` (não mandar lembrete para agendamento cancelado), `d79772d` (substituição)
- Arquivos: `app/Console/Commands/EnviarLembretes.php`, `app/Console/Kernel.php`, `scripts/crontab`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `docs/ARQUITETURA.md` (Lembretes), `contexto/slack/arquitetura.md` (2019-06-03, 2020-02-11)
