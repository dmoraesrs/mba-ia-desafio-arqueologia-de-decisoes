# ADR-009: API REST para o app do paciente, versionada na URL e dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, com Marcos Teixeira e Juliana Prado
- **Relações:** depends on [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Em 2021-02-17 o Rafael e a Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até ali tudo era Blade ([ADR-001](ADR-001-monolito-laravel-com-blade.md)), e o app precisava de uma API. App de loja não permite forçar atualização: "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz).

## Opções consideradas

1. **REST com a versão na URL (`/api/v1/...`)**, proposta pela Beatriz: mais fácil de enxergar no log e de rotear, e no app é só a base URL.
2. **Versão no cabeçalho**, levantada pelo Marcos como "mais correto". Descartada pela facilidade da opção 1.

**Needs Input:**

- Onde a API mora não foi discutido como alternativa: o Rafael só afirma que "a api mora no mesmo monolito, em routes/api.php". As fontes não mostram se um serviço separado foi cogitado.
- O `docs/ARQUITETURA.md` de 2019 previa uma API GraphQL para o app. Nenhuma fonte de 2021 menciona GraphQL nem explica por que o plano foi abandonado.

## Decisão

REST, versão na URL, dentro do monólito, em `routes/api.php` com o prefixo `v1`. A regra de compatibilidade: "a gente não pode quebrar contrato. se mudar muito, vira /api/v2 e a v1 continua viva até o pessoal atualizar" (Beatriz). Fechado pelo Rafael: "REST, /api/v1, Sanctum com um token por dispositivo"; a autenticação é a [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md).

## Consequências

### Positivas

- A `/api/v1` entrou em produção em 2021-03-24 e continua sendo a única versão: o app 3.0 seguiu nela, "não precisou de v2" (Slack #arquitetura, 2023-08-01), e o upgrade para Laravel 10 não mudou nada para fora (2023-07-05).
- Regras de agenda compartilhadas entre painel e API no mesmo código; em 2025 os horários livres da API passaram a usar o serviço de disponibilidade do painel (`8cd4f7d`).

### Negativas

- Toda mudança na v1 precisa preservar o contrato com versões antigas do app instaladas.
- O contrato da v1 foi rascunhado num workspace do Postman, fora do repositório; o link na documentação chegou a apontar para um workspace antigo (Slack #arquitetura, 2021-02-22 e 2022-01-19).

## Divergências entre fontes

O `docs/ARQUITETURA.md` (2019) fala em "App do paciente em React Native, consumindo uma API GraphQL". O código e o Slack de 2021 mostram REST. Adotei código e Slack, que registram a decisão efetivamente tomada; o documento de 2019 é um plano que não se confirmou.

## Evidências

- Commits: `4381c6b` (instala Sanctum e prepara `routes/api.php`), `e75f608` (login do paciente por token), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento), `4f09b9c` (testes da v1), `09c6423` (reagendamento pelo app)
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`, `tests/Feature/Api/AgendamentosTest.php`
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-02-22, 2021-03-24, 2022-01-19, 2023-07-05, 2023-08-01), `docs/ARQUITETURA.md` (Próximos passos)
