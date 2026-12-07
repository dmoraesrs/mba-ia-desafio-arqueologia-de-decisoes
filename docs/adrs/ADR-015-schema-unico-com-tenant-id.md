# ADR-015: Schema único com coluna tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:** supersedes [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md); depends on [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md); relates to [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md)

## Contexto e problema

No deploy de 2022-04-12 o `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas de clínica, e as clínicas cujos schemas ainda não estavam migrados ficaram com erro 500 no painel e no app ([ADR-002](ADR-002-isolamento-por-schema-por-clinica.md), postmortem). A ação "Avaliar o modelo de multi-tenancy" do postmortem foi cumprida na reunião de 2022-05-20, com dois problemas a resolver: o tempo de migration cresce com o número de clínicas (380, com previsão de passar de 600 até o fim de 2023) e o deploy tem um estado misto entre schemas.

## Opções consideradas

1. **(a) Manter um schema por clínica, rodando as migrations em paralelo.** Protótipo da Juliana: 8 processos levariam de 5h30 para perto de 50 minutos. Descartada: só reduz o tempo, que continua crescendo; o estado misto continua; o paralelismo é limitado pela carga do banco no horário de uso, e criar índices em paralelo pode derrubar o desempenho de todos (Thiago).
2. **(b) Um banco por clínica.** Descartada: piora a migração (380 bancos com conexão separada) e complica custo e gestão de conexões, com o limite de conexões do RDS já sendo preocupação.
3. **(c) Schema único com Row Level Security do Postgres.** Descartada: conflita com o pool de conexões (uma requisição pode herdar a variável de sessão da anterior e ver outra clínica, e os jobs teriam o mesmo cuidado) e ninguém do time domina RLS. O Rafael registrou que a ideia pode ser revisitada se o time ganhar experiência.
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.** Proposta do Rafael e do Marcos. Escolhida.

## Decisão

Opção (d). Todas as tabelas de clínica ganham `tenant_id`; a trait `BelongsToTenant` aplica o escopo global `TenantScope` e preenche o campo na criação; o middleware `IdentificarTenant` identifica a clínica do usuário logado (ou do dono do token, na API) e guarda o tenant atual em `TenantContext`; os jobs carregam o identificador no payload; o `tenants:migrate` deixa de existir e volta o `php artisan migrate` normal.

Motivo registrado: a migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto.

Condição: a unificação só começa com a criptografia de campos da [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md) em produção e os dados existentes convertidos. A cópia dos schemas para o schema único foi feita numa janela de sábado; em 2022-06-27 o Thiago registra "janela de sábado concluída, contagens batendo em todas as tabelas".

## Consequências

### Positivas

- Uma migration por deploy, sem estado misto entre clínicas.
- Menos conexões e metadados, com possibilidade de instância de RDS menor (Thiago), registrado na ata como efeito colateral, não como motivo.
- Testes de isolamento entre clínicas na suíte (`f61f605`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`), pedidos pela DPO e pela ata.

### Negativas

- Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigação definida na ata: testes de isolamento e revisão obrigatória desses usos.
- A separação física deixa de existir, o que aumenta o peso dos dados sensíveis em texto claro; daí a condição da [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md).
- A reescrita do `lembretes:enfileirar` na unificação introduziu a comparação de horário em UTC que fez lembretes saírem 3 horas adiantados até o hotfix de 2022-11-08 (`81c9949`; Slack #geral, 2022-11-08).
- A API mudou a forma de achar a clínica: o cabeçalho `X-Clinica` deu lugar ao dono do token (`9356b12`), ver [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md).

## Divergências entre fontes

Sobre o **motivo** da unificação as fontes discordam:

- A ata de 2022-05-20 diz que o motivo é o deploy (tempo de migration e estado misto). A economia de RDS aparece como "efeito colateral bem-vindo" e a ata registra que ela "**não foi motivo da escolha**", com o Rafael pedindo para não vender a mudança internamente como economia.
- No #geral, em 2023-10-17, a Helena diz que "a unificação do banco foi pra economizar no RDS" e o Thiago responde "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata.** Ela é contemporânea à decisão, foi escrita por um participante (Marcos) com todos os decisores presentes, trata o assunto de forma explícita e é coerente com o postmortem, que pediu a avaliação do modelo por causa do deploy. A conversa de 2023 acontece mais de um ano depois, fora do canal técnico, com quem não participou da reunião (Helena) e confirma só que o custo caiu, o que a ata já previa como efeito colateral.

## Needs Input

- A ata manda avisar a DPO para atualizar o RIPD após a data da migração; não há registro de que tenha sido feito.
- As fontes não registram se a revisão obrigatória de `withoutGlobalScopes` e `DB::table` foi formalizada (por exemplo, em regra de revisão de código).

## Evidências

- Commits: `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no schema public com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (teste de isolamento), `827b1b7` (remove schema por clínica), `9356b12` (tenant pelo dono do token), `d7a7363` (remove comandos de migração já executados)
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Console/Commands/UnificarSchemas.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-05-20, 2022-06-27), `contexto/slack/geral.md` (2022-11-08, 2023-10-17)
