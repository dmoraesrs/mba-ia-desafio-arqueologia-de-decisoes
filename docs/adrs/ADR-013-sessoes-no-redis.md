# ADR-013: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:** depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md); depends on [ADR-011](ADR-011-migracao-da-vps-para-a-aws.md); relates to [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

Junto com o sumiço dos anexos, a segunda instância da aplicação trouxe outra reclamação em 2021-08-10: "gente sendo deslogada do nada". A sessão era a padrão do Laravel, em arquivo (`storage/framework/sessions`); quando a requisição trocava de instância, a sessão se perdia (Juliana e Thiago, Slack #arquitetura).

## Opções consideradas

1. **Sessão no Redis que já existia no ElastiCache:** "no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache"; "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael). Escolhida.

**Needs Input:** as fontes não registram outras opções avaliadas (sessão no banco, sessão em cookie, afinidade de sessão no balanceador).

## Decisão

`SESSION_DRIVER=redis`, reaproveitando a conexão Redis da fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)) e o ElastiCache da [ADR-011](ADR-011-migracao-da-vps-para-a-aws.md). O mesmo commit (`4e96d46`) muda também o driver padrão de cache de `file` para `redis`.

## Consequências

### Positivas

- O login sobrevive à troca de instância; as duas instâncias voltaram ao balanceador em 2021-08-18, testadas alternando instância (Slack #arquitetura).
- Nenhum componente novo: o Redis já existia.

### Negativas

- O Redis passou a concentrar fila, sessões e cache (inclusive as travas de lembrete do `lembretes:enfileirar`).

## Evidências

- Commits: `4e96d46` (sessões no redis), `e4cf1d5` (Redis introduzido para a fila)
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10, 2021-08-18), `docs/ARQUITETURA.md` (Autenticação, estado anterior com sessão em arquivo), `docs/postmortems/2022-04-12-deploy-travado.md` (Redis para fila e sessões)
