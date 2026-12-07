# ADR-010: Autenticação do app com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:** depends on [ADR-009](ADR-009-api-rest-versionada-na-url.md); relates to [ADR-015](ADR-015-schema-unico-com-tenant-id.md)

## Contexto e problema

A API do app do paciente ([ADR-009](ADR-009-api-rest-versionada-na-url.md)) precisava autenticar pacientes. A Juliana levantou o requisito que pesou na escolha: revogar o acesso quando o paciente perde o celular ou quando a clínica bloqueia o paciente.

## Opções consideradas

1. **JWT com o pacote tymon jwt-auth**, proposta pela Beatriz, que usava no emprego anterior. Descartada: JWT stateless "é chato de revogar"; as saídas (blacklist no cache ou token curto com refresh) significariam "reinventar sessão em cima de jwt" (Rafael).
2. **Laravel Sanctum:** token opaco guardado no banco, "revogar é apagar a linha", e "é oficial do laravel, menos uma dependência de terceiro" (Beatriz). Escolhida.

## Decisão

Sanctum com um token por dispositivo. O login (`POST /api/v1/auth/token`) recebe e-mail, senha, slug da clínica e nome do dispositivo e devolve um token Bearer. Na época do schema por clínica ([ADR-002](ADR-002-isolamento-por-schema-por-clinica.md)) a tabela `personal_access_tokens` ficava no schema da clínica e o app mandava o slug no login e no cabeçalho `X-Clinica` para o middleware ajustar o `search_path` antes do Sanctum (Slack #arquitetura, 2021-02-18).

## Consequências

### Positivas

- Revogação simples: apagar o token do dispositivo.
- Nenhuma dependência de terceiros para autenticação além do próprio Laravel.

### Negativas

- Cada requisição autenticada consulta a tabela de tokens no banco.
- O vínculo com o tenant dependia do cabeçalho `X-Clinica` enquanto existiu o schema por clínica. Com o schema único ([ADR-015](ADR-015-schema-unico-com-tenant-id.md)) a clínica passou a vir do dono do token (`9356b12`, que remove o middleware por cabeçalho).

## Evidências

- Commits: `4381c6b` (instala Sanctum), `e75f608` (login do paciente por token), `9356b12` (tenant identificado pelo dono do token), `40d1dc9` (upgrade que inclui a coluna `expires_at`)
- Arquivos: `config/sanctum.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `tests/Feature/Api/AuthTokenTest.php`
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-02-18)
