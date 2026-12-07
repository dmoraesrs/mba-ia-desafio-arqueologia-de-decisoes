# ADR-012: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:** depends on [ADR-011](ADR-011-migracao-da-vps-para-a-aws.md); relates to [ADR-013](ADR-013-sessoes-no-redis.md)

## Contexto e problema

Em 2021-08-09 o Thiago subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte a Clínica Movimento reclamou que "o anexo sumiu": o exame enviado de manhã dava 404, uma vez sim, outra não. Os anexos ficavam no disco local `anexos` do servidor (`config/filesystems.php`), dentro do `storage/app` de cada instância; o upload caía numa instância e o download na outra (Slack #arquitetura, 2021-08-10). A segunda instância foi retirada até a solução.

## Opções consideradas

1. **Voltar para uma instância só:** feito como medida temporária, não como solução.
2. **Anexos no S3 com download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos:** escolhida pelo Rafael; "o arquivo nunca fica público".

**Needs Input:** as fontes não registram outras alternativas avaliadas (por exemplo, sistema de arquivos compartilhado entre instâncias ou afinidade de sessão no balanceador).

## Decisão

Anexos no S3. Bucket com bloqueio de acesso público, criptografia e uma role para a aplicação só com put e get nele (Thiago). O upload grava em `tenants/{tenant}/agendamentos/{agendamento}/{uuid}.{ext}` e o download redireciona para uma URL temporária válida por 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`). Os arquivos existentes foram copiados com o comando `anexos:migrar-para-s3` (cerca de 41 mil arquivos) e apagados do disco local em 2021-08-19, depois de conferidas as contagens. Em desenvolvimento, um serviço S3 local no compose.

## Consequências

### Positivas

- A aplicação deixou de guardar arquivos no disco da instância; upload e download funcionam alternando instâncias (teste do Marcos em 2021-08-18).
- O arquivo não fica público: só quem passa pelo login do painel recebe a URL, e ela expira.

### Negativas

- Quem tiver a URL consegue baixar o arquivo enquanto ela valer (10 minutos).
- O ambiente local passou a depender de um emulador de S3 e de um endpoint público separado para gerar URLs acessíveis pelo navegador (`AWS_PUBLIC_ENDPOINT`).
- Ajustes posteriores: content-type dos anexos (`6ac7756`) e adaptação ao Flysystem 3 (`d83fcc2`).

## Divergências entre fontes

O Slack (2021-08-10) fala em "minio no compose de dev", e o commit `72295a3` de fato adiciona o MinIO. No HEAD o serviço `s3` do `docker-compose.yml` usa a imagem S3Mock da Adobe, troca feita em `23ac85a` (2025-07-08) sem discussão nas fontes. Não muda a decisão (S3 em produção); o HLD descreve o estado atual.

## Evidências

- Commits: `72295a3` (disco s3 e serviço s3 local no compose), `1eec607` (anexos no s3 com URL temporária), `220dd2e` (comando para migrar anexos locais), `6ac7756`, `e1f518b` (testes com storage fake), `d7a7363` (remove o comando já executado), `23ac85a` (bucket criado na subida do S3 local)
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php`, `docker-compose.yml`, `tests/Feature/Painel/AnexoTest.php`
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19), `docs/ARQUITETURA.md` (Anexos, estado anterior)
