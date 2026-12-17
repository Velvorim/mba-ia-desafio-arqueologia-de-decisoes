# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:** nenhuma declarada aqui. [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) depende desta decisão.

## Contexto

O MVP precisava de um banco relacional para agenda, pacientes e agendamentos. Na ata do kickoff, o banco aparece só como um item de "Outros pontos de stack": "Banco: Postgres (o Rafael já deixou configurado)". O projeto inicial, criado um dia antes, já vinha com `DB_CONNECTION=pgsql`.

## Opções consideradas

- PostgreSQL (escolhido).
- **Needs Input:** as fontes não registram nenhuma alternativa avaliada (MySQL, que é o padrão do skeleton do Laravel, ou outro banco). Falta saber se houve comparação e com quais opções.

## Decisão

Usar PostgreSQL como banco único da aplicação.

**Needs Input:** o motivo não está registrado. A ata só diz que o Rafael já tinha deixado o Postgres configurado; não diz por quê. Uma hipótese plausível é que o recurso de schemas do Postgres tenha pesado para o isolamento por clínica decidido na mesma reunião ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)), mas nenhuma fonte afirma isso, e por isso ela não é adotada aqui. Pergunta a fazer a quem estava lá (Rafael Lima, Juliana Prado): por que Postgres e não MySQL?

## Consequências

### Positivas

- Permitiu o isolamento por schema (`search_path`) usado de 2019 a 2022 ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)).
- Continua sendo o banco único no HEAD; a versão foi atualizada ao longo do tempo (13 em 2022, 15 em 2023, 16 em 2024) sem troca de tecnologia.
- Em produção passou a rodar como serviço gerenciado (RDS) após a migração para a AWS ([ADR-011](ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md)).

### Negativas

- O `now()` do Postgres em UTC contra horários gravados no fuso de Brasília causou o incidente de lembretes adiantados em 2022-11-08 (consequência de uso, não da escolha em si).
- Por ser o único banco, concentra carga de painel, API, worker e agendador; o limite de conexões do RDS já era preocupação em 2022 (ata de 2022-05-20).

## Evidências

- Commits: `c5c258b` (projeto inicial com `DB_CONNECTION=pgsql` no `.env.example`), `ea99585` (postgres 13), `3962b4f` (postgres 15), `c83bd4a` (postgres 16).
- Arquivos: `config/database.php`, `docker-compose.yml`, `.env.example`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, "Banco: Postgres (o Rafael já deixou configurado)"); `docs/ARQUITETURA.md` ("O banco é PostgreSQL").
