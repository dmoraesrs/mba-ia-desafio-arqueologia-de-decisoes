# ADR-004: Lembrete de consulta ao paciente por e-mail

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado
- **Relações:** superseded by [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)

## Contexto e problema

O escopo do MVP combinado com as três clínicas parceiras incluía "lembrete do atendimento para o paciente por e-mail". Os pacientes não acessariam o sistema; o app do paciente ficou fora do MVP. O envio usaria o "SMTP do provedor da VPS por enquanto".

## Opções consideradas

1. **E-mail**, pelo SMTP do provedor da VPS.

**Needs Input:** as fontes não registram se SMS, WhatsApp ou outro canal foram cogitados em 2019, nem por que o e-mail foi o escolhido além de constar no escopo combinado com as parceiras.

## Decisão

Lembrete por e-mail. O commit `2187466` cria o Mailable `LembreteConsulta` e a view `resources/views/emails/lembrete.blade.php`; o paciente recebe o e-mail com até 24 horas de antecedência (`docs/ARQUITETURA.md`). A forma de disparo (comando síncrono no cron) é uma decisão separada, registrada na [ADR-005](ADR-005-envio-sincrono-de-lembretes-pelo-cron.md).

## Consequências

### Positivas

- Nenhum provedor externo além do SMTP já contratado com a VPS.

### Negativas

- Em 2020-03-10 a Helena relatou que seis clínicas diziam que "paciente não lê e-mail" e que a Odonto Vila Mariana mediu faltas de 22% em fevereiro (Slack #arquitetura). Isso levou à troca do canal na [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md).

## Ciclo de vida

- 2020-03-10: o e-mail vira uma implementação da interface `CanalLembrete` (`EmailCanal`, commit `850b301`), ver [ADR-007](ADR-007-interface-canal-lembrete.md).
- 2020-03-16: o canal padrão passa de `email` para `sms` em `config/lembretes.php` (`ecca671`). A partir daqui o e-mail deixa de ser o canal dos lembretes, substituído pela [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md).
- 2023-09-12: a cadeia de canais passa a ser `['whatsapp', 'sms']` (`16d93d2`); o `EmailCanal` fica no código sem uso.
- 2023-12-05: o `EmailCanal` é apagado (`5b4aca3`) e, em 2024-06-11, o mailhog sai do compose (`9ca4b39`). **Needs Input:** nenhum rastro comenta essas remoções; pelo código, são limpeza do que já não era usado, por isso não viraram ADR própria (ver o índice).

## Evidências

- Commits: `2187466` (lembrete de consulta por e-mail), `850b301` (EmailCanal), `ecca671` (canal padrão vira sms), `5b4aca3` (remove canal de e-mail), `9ca4b39` (remove mailhog)
- Arquivos: `app/Mail/LembreteConsulta.php`, `resources/views/emails/lembrete.blade.php`, `app/Lembretes/Canais/EmailCanal.php`, `config/lembretes.php`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2), `docs/ARQUITETURA.md` (Lembretes), `contexto/slack/arquitetura.md` (2020-03-10)
