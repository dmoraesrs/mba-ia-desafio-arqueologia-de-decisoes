# ADR-008: SMS via Twilio como canal dos lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Marcos Teixeira, Juliana Prado
- **Relações:** supersedes [ADR-004](ADR-004-lembretes-ao-paciente-por-e-mail.md); depends on [ADR-007](ADR-007-interface-canal-lembrete.md); amended by [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)

## Contexto e problema

Em 2020-03-10 a Helena relatou que seis clínicas diziam a mesma coisa: "paciente não lê e-mail". A Odonto Vila Mariana mediu faltas de 22% em fevereiro. As clínicas pediam SMS e muitas pediam WhatsApp.

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário** (por exemplo, 24 h e 2 h antes), sugerida pelo Marcos. Descartada: "o paciente não abre o e-mail, não é questão de horário" (Helena); "ficar só no e-mail não resolve as faltas" (Rafael).
2. **WhatsApp:** "whatsapp oficial hoje é bem burocrático" (Juliana). Não seguiu naquele momento.
3. **SMS por provedor externo:** "sms dá pra fazer rápido" (Juliana). Escolhida. Provedor: Twilio, "API simples e tem número brasileiro" (Rafael).

**Needs Input:** as fontes não registram outros provedores de SMS comparados com o Twilio, nem o custo por mensagem considerado na decisão ("uns centavos, te mando a planilha"; a planilha não está nas fontes).

## Decisão

SMS pelo Twilio, implementado como mais um `CanalLembrete` ([ADR-007](ADR-007-interface-canal-lembrete.md)), com um canal único para todas as clínicas configurado no `.env`. O canal padrão em `config/lembretes.php` passou de `email` para `sms` (`ecca671`). O rollout começou pelas três parceiras em 2020-03-16 e seguiu para as demais na semana seguinte se não aparecesse problema.

## Consequências

### Positivas

- O lembrete passou a chegar por um canal que o paciente lê mais que o e-mail, que era o pedido das clínicas.
- Credenciais do Twilio ficam fora do código, no `.env` de produção, compartilhadas pelo cofre de senhas (Slack #arquitetura, 2020-03-11).

### Negativas

- Custo por mensagem. Em 2023 o SMS é descrito como "caro por mensagem" e com leitura bem menor que o WhatsApp, com 18% de faltas no piloto (Slack #geral, 2023-09-12).
- Dependência de provedor externo: em 2024-03-11 o Twilio ficou instável, com timeouts que deixaram jobs presos e alguns repetidos (Slack #arquitetura, 2024-03-12; `83763e2`).
- Telefone sem DDD quebrava o envio e precisou de correção (`13eb367`).

## Ciclo de vida

Emendada pela [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) em 2023-09-12: o WhatsApp vira o canal principal e o SMS continua como fallback para quem não deu aceite ou quando o WhatsApp falha.

## Evidências

- Commits: `8aad430` (canal de SMS, Twilio), `ecca671` (config dos lembretes no env), `13eb367` (telefone sem DDD no SMS), `83763e2` (timeout, tries e backoff)
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `.env.example`
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16, 2024-03-12), `contexto/slack/geral.md` (2023-09-12)
