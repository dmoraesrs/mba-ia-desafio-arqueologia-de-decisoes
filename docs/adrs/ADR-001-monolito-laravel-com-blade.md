# ADR-001: Monólito Laravel com telas Blade renderizadas no servidor

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), com Helena Duarte (CEO) no kickoff
- **Relações:** nenhuma

## Contexto e problema

A Horalis nasceu como MVP de três meses para três clínicas parceiras, com produção prevista para o começo de julho de 2019 e prazo tratado como inegociável porque a primeira mensalidade das parceiras começava a contar em julho. O escopo era agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório simples. Era preciso escolher a stack e a forma de construir o sistema com um time de duas pessoas.

## Opções consideradas

1. **Monólito em PHP com Laravel e telas renderizadas no servidor em Blade**, sem front-end separado.
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção 1. Um monólito Laravel (5.8 na época) com as telas em Blade e CSS simples, sem build de JavaScript. O commit `92b00f0` remove o front-end do skeleton (Vue, Sass, webpack) com a mensagem "vamos de blade puro".

Motivos registrados na ata do kickoff:

- Rafael e Juliana dominam PHP e Laravel e já entregaram projetos assim;
- com três meses de prazo não havia espaço para aprender stack nova nem para manter dois projetos (API e front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

A opção 2 foi descartada porque ninguém do time tinha experiência real com essa combinação e o prazo não comportava a curva de aprendizado.

## Consequências

### Positivas

- Um único projeto para construir, testar e publicar; o MVP entrou no ar para as três parceiras em 2019-07-01 (Slack #arquitetura).
- Quando o app do paciente chegou, a API foi construída dentro do mesmo monólito, em `routes/api.php` ([ADR-009](ADR-009-api-rest-versionada-na-url.md)), sem segundo projeto de back-end.
- A stack segue no HEAD: Laravel 10 com PHP 8.2 (`composer.json`), após upgrades sucessivos (`5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`).

### Negativas

- A própria ata registra a ressalva do Rafael: a escolha pode precisar ser revista "se houver app ou front mais rico".
- Toda a interface do painel depende de recarregar páginas renderizadas no servidor; não há camada de front-end reaproveitável.

## Divergências entre fontes

- **Data.** A ata de 2019-04-02 registra a decisão e lista "criar repositório, projeto Laravel e ambiente na VPS até 05/04" como próximo passo, mas os commits `c5c258b` (projeto inicial Laravel 5.8) e `92b00f0` (remove o front-end do skeleton) são de 2019-04-01, um dia antes da reunião. Adotei 2019-04-01, data do primeiro registro da decisão nas fontes; a ata formaliza o que já estava em prática.
- **Planos futuros.** O `docs/ARQUITETURA.md` (julho de 2019) lista como próximos passos um app em React Native com API GraphQL e a separação da agenda num microsserviço em 2020. Nenhum dos dois aparece no código nem no histórico; o documento descreve intenção, não decisão.

## Evidências

- Commits: `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` (remove frontend do skeleton), `5a498bb` (layout base do painel), `40d1dc9` (upgrade para Laravel 10 e PHP 8.2)
- Arquivos: `composer.json`, `webpack.mix.js` (removido em `92b00f0`), `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `routes/web.php`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `docs/ARQUITETURA.md` (Visão geral e Próximos passos), `contexto/slack/arquitetura.md` (2019-07-01)
