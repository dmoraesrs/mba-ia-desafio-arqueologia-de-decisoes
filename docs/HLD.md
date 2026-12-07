# HLD: Horalis no estado atual

Retrato da Horalis como ela está no HEAD do repositório, conferido no código. Onde a informação vem só dos rastros (produção na AWS, por exemplo), o texto diz isso. As escolhas que têm ADR vigente linkam a ADR; o histórico completo das decisões está em [docs/adrs/README.md](adrs/README.md).

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. Tecnicamente, o sistema precisa:

- servir o painel web da equipe da clínica (recepção, profissionais e administração) para agenda, pacientes, profissionais, anexos e lista de espera;
- expor uma API para o app do paciente consultar horários livres, marcar, reagendar, listar e cancelar agendamentos;
- enviar lembretes automáticos de consulta com até 24 horas de antecedência;
- manter os dados de centenas de clínicas (900 ativas em fevereiro de 2025, segundo o #geral) numa base só, sem que uma clínica enxergue dados de outra, com CPF e notas clínicas cifrados.

## 2. Arquitetura geral

Monólito Laravel 10 em PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)) com duas portas de entrada no mesmo código: o painel em Blade (`routes/web.php`) e a API REST `/api/v1` (`routes/api.php`, [ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)). A mesma imagem roda em três papéis: aplicação web (PHP-FPM atrás do nginx), worker de filas e scheduler. O estado fica fora das instâncias: PostgreSQL para os dados, Redis para fila, sessões e cache ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md), [ADR-013](adrs/ADR-013-sessoes-no-redis.md)) e S3 para os anexos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). Multi-tenancy em schema único com `tenant_id` e escopo global ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)).

```
navegador (painel) --HTTP--> nginx --FastCGI--> app (PHP-FPM, Laravel) --SQL--> PostgreSQL
app do paciente --HTTP/JSON /api/v1--> nginx          |--> Redis (sessões, cache, fila)
                                                      |--> S3 (anexos; download por URL pré-assinada)
scheduler (schedule:work) --> lembretes:enfileirar --> Redis (fila notificacoes)
worker (queue:work) --> EnviarLembreteAgendamento --> WhatsApp Cloud API ou Twilio (SMS)
app e worker --> Sentry (erros)
```

**Ambiente de desenvolvimento** (`docker-compose.yml`): `nginx` (1.27.5), `app` (PHP 8.2 FPM, roda migrations e seed na primeira subida), `worker`, `scheduler`, `postgres` (16.15), `redis` (7.2.16) e `s3` (emulador S3Mock da Adobe, com o bucket `horalis-anexos` criado na subida). Os canais de lembrete usam o driver `log` por padrão (`.env.example`).

**Produção** (só pelos rastros; não há IaC nem pipeline no repositório): AWS, com PostgreSQL no RDS, Redis no ElastiCache, S3, duas instâncias da aplicação atrás de um balanceador, contêiner de worker, Sentry e deploy por pipeline ([ADR-011](adrs/ADR-011-migracao-da-vps-para-a-aws.md); postmortem de 2022 e Slack #arquitetura de 2021). O scheduler em contêiner próprio vem de `d93c79b`.

## 3. Componentes

| Componente | Onde está | Responsabilidade |
|------------|-----------|------------------|
| Controllers do painel | `app/Http/Controllers/*Controller.php` | Agenda do dia, criação e mudança de status de agendamento, pacientes (listagem, busca por nome e por CPF, cadastro com aceite de WhatsApp), profissionais, anexos, lista de espera, login |
| Controllers da API v1 | `app/Http/Controllers/Api/V1/` | Login do paciente por token, horários livres, listar, criar (inclusive reagendar com `reagendar_de`) e cancelar agendamentos; `AgendamentoResource` formata a saída |
| Identificação do tenant | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/` | Lê o `tenant_id` do usuário autenticado (sessão no painel, dono do token na API) e o guarda no `TenantContext`; `BelongsToTenant` e `TenantScope` filtram e preenchem `tenant_id` nos models ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)) |
| Serviço de disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres, conflito entre agendamentos e dias bloqueados (bloqueios e feriados de `config/feriados.php`); usado pelo painel e pela API |
| Armazenamento de anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no disco `s3` e gera URL temporária de 10 minutos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) |
| Criptografia de dados do paciente | casts `encrypted` em `app/Models/Paciente.php` e `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php` | `cpf` e `notas_clinicas` cifrados; `cpf_hash` (HMAC-SHA256) para busca ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas.md)) |
| Enfileiramento de lembretes | `app/Console/Commands/EnfileirarLembretes.php`, agendado em `app/Console/Kernel.php` | A cada 10 minutos, com `withoutOverlapping`, seleciona por clínica os agendamentos das próximas 24 h (no fuso da clínica) e despacha um job por lembrete, com trava no cache ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)) |
| Job de lembrete | `app/Jobs/EnviarLembreteAgendamento.php` | Fila `notificacoes`, 3 tentativas, timeout de 30 s, backoff de 30, 120 e 300 s; monta a mensagem e chama o canal |
| Canais de lembrete | `app/Lembretes/` | Interface `CanalLembrete` ([ADR-007](adrs/ADR-007-interface-canal-lembrete.md)); `CanalComFallback` percorre `['whatsapp', 'sms']`; `WhatsAppCloud` ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)), `SmsTwilio` ([ADR-008](adrs/ADR-008-sms-via-twilio-como-canal-de-lembrete.md)) e `LogCanal` para ambientes sem envio real |
| Eventos de agendamento | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Na mudança de status: registra no log e, no cancelamento, marca como avisadas as entradas da lista de espera do dia |
| Relatório de faltas | `app/Console/Commands/RelatorioFaltas.php` | Comando manual `relatorios:faltas {clinica} --mes=AAAA-MM` com a taxa de faltas por profissional |
| Tratamento de erros | `app/Exceptions/Handler.php` | Envia exceções não tratadas ao Sentry |

## 4. Fluxo de requisição

**Painel (ex.: criar agendamento).** Navegador envia `POST /agendamentos` ao nginx, que repassa por FastCGI ao PHP-FPM. O grupo `web` inicia a sessão (Redis) e verifica CSRF; `auth` exige login e `tenant` (`IdentificarTenant`) define a clínica no `TenantContext`. O controller valida, usa o serviço de disponibilidade para checar conflito e grava o agendamento; o `TenantScope` garante que leituras e gravações fiquem na clínica. A resposta é uma view Blade renderizada no servidor.

**API do app (ex.: marcar consulta).** O app chama `POST /api/v1/auth/token` com e-mail, senha, slug da clínica e dispositivo e recebe um token Sanctum ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)). Nas chamadas seguintes manda `Authorization: Bearer`; o grupo `api` aplica limite de 60 requisições por minuto por usuário ou IP; `auth:sanctum` identifica o paciente e `tenant` define a clínica a partir do dono do token. `POST /api/v1/agendamentos` confere o horário dentro de uma transação e responde 409 se ele acabou de ser ocupado.

**Anexo.** Upload pelo painel grava no S3; `GET /anexos/{id}` confere o login e redireciona para a URL pré-assinada, que o navegador baixa direto do S3.

**Lembrete.** O scheduler roda `lembretes:enfileirar` a cada 10 minutos; para cada clínica calcula o "agora" no fuso dela, seleciona agendamentos agendados ou confirmados, sem lembrete, nas próximas 24 h, e despacha `EnviarLembreteAgendamento` na fila `notificacoes` do Redis. O worker executa o job: tenta WhatsApp (se o paciente aceitou e tem telefone) e, sem aceite ou em falha, SMS; grava `lembrete_enviado_em`. Se nenhum canal enviar, o job falha e volta à fila até esgotar as tentativas, indo para `failed_jobs`.

## 5. Modelo de dados

PostgreSQL, schema único. Todas as tabelas de clínica têm `tenant_id` com chave estrangeira para `tenants` (`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`).

| Tabela | Conteúdo principal |
|--------|--------------------|
| `tenants` | Clínica: nome, slug, `timezone` (padrão `America/Sao_Paulo`) |
| `users` | Equipe da clínica: nome, e-mail, senha, `papel` (admin, recepcao, profissional), `tenant_id` |
| `profissionais`, `servicos` | Quem atende e o que é atendido (duração do serviço define o fim do agendamento) |
| `disponibilidades`, `bloqueios` | Faixas de atendimento por dia da semana; folgas e férias, com `data_fim` para vários dias |
| `pacientes` | Nome, `cpf` cifrado, `cpf_hash`, telefone, e-mail, nascimento, senha do app, `aceita_whatsapp`; e-mail único por clínica |
| `agendamentos` | Paciente, profissional, serviço, início, fim, status (agendado, confirmado, cancelado, faltou, realizado), `notas_clinicas` cifradas, `link_teleconsulta`, `convenio`, `lembrete_enviado_em` |
| `anexos` | Caminho no S3, nome original, tipo e tamanho, por agendamento |
| `lista_espera` | Paciente, data desejada, profissional opcional, `avisado_em` |
| `personal_access_tokens` | Tokens Sanctum dos pacientes, com `expires_at` |
| `failed_jobs`, `password_resets` | Infraestrutura do Laravel |

## 6. Interfaces públicas

**Painel (sessão e CSRF):** `GET /login`, `POST /login`, `POST /logout`, `GET /agenda`, `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}`, `POST /pacientes`, `GET /profissionais`, `GET /lista-espera`.

**API do app, `/api/v1` (token Bearer do Sanctum, salvo o login):**

| Método e rota | Uso |
|---------------|-----|
| `POST /api/v1/auth/token` | Login do paciente (e-mail, senha, slug da clínica, dispositivo); devolve o token |
| `GET /api/v1/horarios` | Horários livres de um profissional para um serviço e data |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, paginados |
| `POST /api/v1/agendamentos` | Marca consulta; com `reagendar_de`, reagenda; 409 se o horário foi ocupado |
| `DELETE /api/v1/agendamentos/{id}` | Cancela; 404 para agendamento de outro paciente |

**Operação:** `GET /health` responde `{"status":"ok"}`. Comandos: `lembretes:enfileirar` (agendado), `relatorios:faltas` e `pacientes:criptografar` (manuais).

**Integrações de saída:** WhatsApp Cloud API (`graph.facebook.com`, mensagem por template), Twilio (`api.twilio.com`, SMS), S3 e Sentry.

## 7. Escalabilidade

- A aplicação web não guarda estado local: sessões e cache no Redis e anexos no S3 permitem várias instâncias atrás do balanceador; em produção são duas (postmortem de 2022, [ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](adrs/ADR-013-sessoes-no-redis.md)).
- O envio de lembretes é assíncrono e escala pelo número de workers; o enfileiramento só seleciona IDs e despacha ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)).
- Migrations rodam uma vez por deploy, independentemente do número de clínicas ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)).
- Pontos únicos: uma instância de RDS e um Redis compartilhado por fila, sessão e cache; o `lembretes:enfileirar` percorre todas as clínicas em sequência a cada execução.

## 8. Segurança

- **Isolamento entre clínicas** por escopo global do Eloquent e middleware de tenant, coberto por `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)).
- **Dados sensíveis:** `cpf` e `notas_clinicas` cifrados com o cast `encrypted` (chave `APP_KEY`); busca por CPF via HMAC-SHA256 com `CPF_HASH_KEY` separada; CPF, hash e senha ocultos na serialização do paciente ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas.md)).
- **Autenticação:** painel por e-mail e senha com sessão no Redis; app por token opaco do Sanctum, revogável ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)). Senhas com hash.
- **Proteções HTTP:** CSRF no grupo `web`, limite de 60 requisições por minuto na API, `TrustProxies` para rodar atrás do balanceador, nginx bloqueando arquivos ocultos.
- **Anexos:** bucket sem acesso público; download só por URL pré-assinada de 10 minutos, depois do login ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).
- **Credenciais** de Twilio, WhatsApp, AWS e Sentry por variáveis de ambiente.

## 9. Observabilidade

- **Erros:** Sentry (pacote sentry-laravel 4, `Integration::captureUnhandledException`); `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`, ou seja, sem tracing de desempenho por padrão.
- **Logs:** `LOG_CHANNEL=stderr` no `.env.example` (padrão do `config/logging.php` é `stack` com `single`). Eventos de negócio registrados: mudança de status de agendamento, aviso à lista de espera, falha por canal de lembrete e lembretes no `LogCanal`.
- **Saúde:** `GET /health` responde sem consultar banco, Redis ou S3; no compose, o healthcheck do `app` só confere que a inicialização terminou.
- **Filas:** jobs que esgotam as tentativas vão para `failed_jobs` e podem ser reprocessados com `queue:retry`.
- Não há métricas expostas pela aplicação no repositório.

## 10. Riscos

Riscos observados no código e nos rastros. São constatações para o time avaliar, não decisões.

| Risco | Evidência |
|-------|-----------|
| Consulta que escape do escopo global (`DB::table`, SQL cru, `withoutGlobalScopes`) pode expor dados de outra clínica; o `TenantScope` só filtra quando há tenant no contexto, então comandos e jobs sem contexto enxergam todas as clínicas e dependem de filtro explícito | `app/Tenancy/TenantScope.php`, `app/Console/Commands/EnfileirarLembretes.php`; ata de 2022-05-20 |
| Papéis (admin, recepção, profissional) existem no cadastro mas nenhuma rota ou view restringe ação por papel | `app/Models/User.php`; nenhum uso de `ehAdmin`, `Gate` ou `authorize` em `app/` |
| Tokens do Sanctum sem expiração configurada (`expiration => null`) | `config/sanctum.php` |
| Perda ou troca descontrolada de `APP_KEY` ou `CPF_HASH_KEY` deixa CPF e notas clínicas ilegíveis ou a busca por CPF quebrada; não há registro de onde ficam e como são rotacionadas | [ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas.md) |
| Redis é ponto único para fila, sessões, cache e travas de lembrete | `config/queue.php`, `config/session.php`, `config/cache.php` |
| O health check não testa dependências, então o balanceador pode manter no ar uma instância sem banco ou Redis | `routes/web.php` |
| A lista de espera é marcada como "avisada" no cancelamento, mas o listener só grava log; nenhum canal envia mensagem ao paciente | `app/Listeners/AvisarListaEspera.php` |
| Dependência de dois provedores externos para lembrete (Meta e Twilio); instabilidade já gerou jobs presos e reenvios | Slack #arquitetura (2024-03-12), `83763e2` |
| Infraestrutura de produção, pipeline de deploy e procedimento de pausar o worker em migrations não estão no repositório; o conhecimento está nos rastros e nas pessoas | postmortem de 2022; [ADR-011](adrs/ADR-011-migracao-da-vps-para-a-aws.md) |
| Documentação desatualizada: o `docs/ARQUITETURA.md` (2019) ainda descreve schema por clínica, anexos em disco local, sessão em arquivo, lembretes por e-mail e VPS única, e pode induzir quem o ler a tratar isso como vigente | `docs/ARQUITETURA.md` |
| Atualização do RIPD após a unificação sem registro de conclusão | ata de 2022-05-20; [ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md) |
