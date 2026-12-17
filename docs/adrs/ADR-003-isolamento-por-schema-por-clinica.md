# ADR-003: Isolamento dos dados por clínica com um schema do Postgres por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO), com orientação do advogado da empresa
- **Relações:**
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)
  - superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto

O sistema guardaria dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa (Dr. Otávio) recomendou isolar os dados de cada clínica "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra".

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`) no mesmo banco, com as mesmas tabelas.
2. **Banco único com coluna `clinica_id`** em cada tabela, filtrando nas consultas.

## Decisão

Opção 1. A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica". Com schemas separados, uma consulta esquecida não enxerga outra clínica.

Implementação (maio de 2019):

- schema `public` com `tenants` e `users`; schema `clinica_<slug>` com as tabelas do dia a dia;
- middleware `DefinirSchemaTenant` troca o `search_path` para `clinica_<slug>, public` conforme o usuário logado;
- migrations da clínica separadas em `database/migrations/tenant`, aplicadas schema a schema pelo comando `tenants:migrate`;
- comando `tenants:criar` cria o registro, o schema e o admin de uma clínica nova.

## Consequências

### Positivas

- Um filtro esquecido numa consulta não mostrava dados de outra clínica, que era o objetivo da orientação jurídica.

### Negativas

- A ata já previa o custo: "vai ser preciso um jeito de rodar as migrations em todos os schemas".
- O tempo de migration cresceu com o número de clínicas: cerca de 10 minutos com ~60 clínicas em 2020 e 5h30 com 380 schemas no incidente de 2022-04-12, com estado misto (código novo no ar e schemas ainda não migrados) e erro 500 para as clínicas não migradas.
- Esses problemas levaram à reavaliação do modelo e à substituição por schema único com `tenant_id` em 2022 ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). O comando `tenants:migrate`, o middleware `DefinirSchemaTenant` e o `GerenciadorSchemas` foram removidos em `827b1b7`.

## Evidências

- Commits: `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica: migrations separadas e `search_path` no middleware), `797ec44` (comando `tenants:migrate`), `47031f4` (`tenants:criar`), `827b1b7` (remoção do schema por clínica).
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php` e `app/Console/Commands/TenantsMigrate.php` (existem no histórico até `827b1b7`); `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 3, "Dados das clínicas e LGPD"); `docs/ARQUITETURA.md`; `docs/postmortems/2022-04-12-deploy-travado.md` (causa raiz).

Observação: o `docs/ARQUITETURA.md` ainda descreve este modelo como vigente; ele está desatualizado em relação ao HEAD e não foi alterado (ver [HLD](../HLD.md), seção Riscos).
