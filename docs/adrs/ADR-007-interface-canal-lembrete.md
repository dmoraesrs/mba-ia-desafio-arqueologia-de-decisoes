# ADR-007: Interface CanalLembrete para desacoplar o job do canal de envio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, com Helena Duarte, Juliana Prado e Marcos Teixeira
- **Relações:** depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)

## Contexto e problema

Na mesma conversa em que o time decidiu adotar SMS ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)), a Helena pediu: "e um dia vai ter WhatsApp, deixa preparado". O job `EnviarLembreteAgendamento` ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)) enviava e-mail diretamente.

## Opções consideradas

1. **O job chama o provedor de SMS diretamente.** Descartada pelo Rafael: "então o job não chama o Twilio direto".
2. **Uma interface de canal com uma implementação por canal**, e o job dependendo só da interface.

**Needs Input:** a opção 1 aparece apenas como frase de recusa; as fontes não detalham outra alternativa discutida.

## Decisão

Opção 2. Interface `CanalLembrete` com `enviar($paciente, $mensagem)`. O e-mail vira uma implementação (`EmailCanal`), o SMS outra, e "quando vier whatsapp é só mais uma". A escolha do canal fica simples: "um canal pra todo mundo, configurado no .env", e não por clínica, como a Juliana perguntou.

## Consequências

### Positivas

- Em 2023 o WhatsApp entrou como mais uma implementação, com uma cadeia que tenta o WhatsApp e cai para o SMS, e "quase não mexemos no job"; "a interface de 2020 se pagou" (Slack #geral, 2023-09-12, [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)).
- Um canal de log para desenvolvimento (`LogCanal`, `8e6ba6a`) evita envio real fora de produção.
- Os canais são testados isoladamente (`4c4d6a8`, `0e38e8f`).

### Negativas

- O canal é o mesmo para todas as clínicas; não há escolha por clínica.
- A interface cresceu depois: `16d93d2` acrescenta `nome()` e `aceita()` para a cadeia com fallback.

## Evidências

- Commits: `850b301` (interface de canal para os lembretes), `8e6ba6a` (canal log em dev), `4c4d6a8` (testes dos canais), `16d93d2` (cadeia com fallback)
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php`, `app/Lembretes/Canais/LogCanal.php`, `app/Providers/AppServiceProvider.php`
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10), `contexto/slack/geral.md` (2023-09-12)
