# ADR-016: WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, com Marcos Teixeira, Juliana Prado e Beatriz Nogueira
- **Relações:** amends [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md); depends on [ADR-007](ADR-007-interface-canal-lembrete.md)

## Contexto e problema

O SMS ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)) resolvia parte das faltas, mas o WhatsApp era pedido pelas clínicas desde 2020 (Helena). Um piloto com 40 clínicas em julho e agosto de 2023 mediu faltas caindo de 18% para 11% (Rafael, Slack #geral, 2023-09-12).

## Opções consideradas

1. **Ficar só no SMS.** Descartada: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
2. **WhatsApp por um BSP (intermediário).** Dois BSPs foram olhados e descartados: "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana).
3. **WhatsApp direto na Cloud API da Meta.** Escolhida: "template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

**Needs Input:** as fontes não nomeiam os dois BSPs avaliados nem registram quando e por quem o piloto de julho foi decidido.

## Decisão

A partir de 2023-09-12 o WhatsApp é o canal principal dos lembretes em todas as clínicas, só para pacientes com `aceita_whatsapp` marcado. Sem aceite, ou se a mensagem falhar, sai SMS como antes. Implementação: `WhatsAppCloud` como mais um `CanalLembrete` ([ADR-007](ADR-007-interface-canal-lembrete.md)) e `CanalComFallback`, que percorre `config('lembretes.canais')` (`['whatsapp', 'sms']`). O aceite fica no cadastro do paciente no painel; no app, "entra na próxima versão" (Beatriz).

## Consequências

### Positivas

- Queda de faltas no piloto de 18% para 11% (números divulgados como "nas clínicas do piloto").
- Entrou "quase sem mexer no job", graças à interface de 2020.
- Sem intermediário adicional guardando dado de paciente.

### Negativas

- Dependência de template aprovado no gerenciador da Meta e de credenciais próprias (`WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`).
- O SMS continua necessário como fallback, então os dois provedores (Meta e Twilio) seguem em uso.
- O `EmailCanal` ficou fora da cadeia e foi apagado depois (`5b4aca3`, 2023-12-05).

## Evidências

- Commits: `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback)
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`
- Rastros: `contexto/slack/geral.md` (2023-09-12, 2023-09-13), `contexto/slack/arquitetura.md` (2020-03-10)
