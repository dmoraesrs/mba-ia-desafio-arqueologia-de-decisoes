# ADR-014: Criptografia em nível de campo para CPF e notas clínicas, com hash do CPF para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por orientação de Paula Mendes (DPO, consultoria externa); implementação com Juliana Prado
- **Relações:** nenhuma

## Contexto e problema

Depois do incidente de 2022-04-12, o time passou a avaliar guardar os dados de todas as clínicas juntos (ver [ADR-015](ADR-015-schema-unico-com-tenant-id.md)) e consultou a DPO. No e-mail de 2022-05-03 ela explica que unificar não é proibido pela LGPD, mas remove a proteção que vinha "de graça" da separação por schema ([ADR-002](ADR-002-isolamento-por-schema-por-clinica.md)): com tudo numa base só, qualquer pessoa ou rotina com acesso ao banco, ou uma consulta mal escrita que traga registros de outra clínica, enxerga os dados em texto claro. A recepção busca paciente por CPF o tempo todo.

## Opções consideradas

1. **Confiar só na criptografia em repouso do banco gerenciado.** Descartada pela DPO: protege contra levar o disco ou um backup, não contra acesso pela aplicação nem contra consultas.
2. **Criptografar notas clínicas e CPF campo a campo na aplicação, com um hash com chave do CPF para a busca**, chave do hash separada do banco. Escolhida.
3. **Unificar primeiro e "criptografar depois".** Descartada pela DPO: a criptografia deve estar em produção e os dados convertidos antes da unificação.

## Decisão

Em 2022-05-04 o Rafael responde à DPO: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu". A ata de 2022-05-20 detalha: `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel; coluna `cpf_hash` com HMAC-SHA256 e chave própria (`CPF_HASH_KEY`); conversão dos dados existentes em todos os schemas pelo comando `pacientes:criptografar`. Os casts e o `cpf_hash` estavam em produção desde 2022-05-17, e a ata condiciona a unificação a essa conversão.

## Consequências

### Positivas

- Quem consulta a tabela diretamente vê texto cifrado em `cpf` e `notas_clinicas`; só a aplicação, com a chave, lê.
- A busca por CPF continua funcionando, comparando o `cpf_hash` (`HashCpf::gerar`).
- Testes cobrem a criptografia e a busca (`0b019de`, `tests/Feature/CriptografiaTest.php`).

### Negativas

- A busca por CPF passa a ser só por igualdade exata do número (hash), não por trecho.
- A coluna `cpf` precisou virar `text` para caber o valor cifrado (`database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`).
- Duas chaves passam a ser críticas para ler os dados: a `APP_KEY` (cast `encrypted`) e a `CPF_HASH_KEY`.

## Needs Input

- As fontes não dizem onde as chaves ficam guardadas em produção nem como são rotacionadas.
- A ata manda avisar a DPO para atualizar o RIPD; não há registro de que isso tenha sido feito.

## Evidências

- Commits: `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes)
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md` (Condição para a migração)
