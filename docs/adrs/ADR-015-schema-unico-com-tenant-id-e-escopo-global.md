# ADR-015: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)
  - amends [ADR-010](ADR-010-autenticacao-da-api-com-laravel-sanctum.md)

## Contexto

No deploy de 2022-04-12, o `tenants:migrate` levou 5h30 para passar pelos 380 schemas, e as clínicas cujos schemas ainda não estavam migrados ficaram com erro 500 ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)). O postmortem criou a ação "Avaliar o modelo de multi-tenancy". A reunião de 2022-05-20 partiu de dois problemas: o tempo de migration cresce com o número de clínicas (previsão de passar de 600 até o fim de 2023) e o deploy tem estado misto.

## Opções consideradas

1. **(a) Manter schema por clínica, com migrations em paralelo.** Protótipo da Juliana: de 5h30 para perto de 50 minutos com 8 processos. Descartada: só reduz o tempo, o estado misto continua e o paralelismo é limitado pela carga do banco no horário de uso.
2. **(b) Um banco por clínica.** Descartada: piora a migração (380 bancos) e a gestão de conexões, já que o limite de conexões do RDS "já é uma preocupação".
3. **(c) Schema único com Row Level Security do Postgres.** Descartada: conflita com o pool de conexões (risco de uma requisição herdar a variável de sessão da anterior) e "ninguém do time domina RLS". Rafael registrou que pode ser revisitada.
4. **(d) Schema único com `tenant_id` e escopo global na aplicação.** Escolhida.

## Decisão

Opção (d). Todas as tabelas de clínica ganham `tenant_id`; a trait `BelongsToTenant` aplica um escopo global (`TenantScope`) e preenche o campo na criação; o middleware `IdentificarTenant` identifica a clínica do usuário logado (ou do dono do token, na API) e guarda o tenant atual em `TenantContext`; o `tenants:migrate` deixa de existir e volta o `php artisan migrate` normal. Motivo: a migration roda uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto.

Condição: a unificação só começaria depois da criptografia por campo em produção e dos dados existentes convertidos ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). A migração foi feita numa janela de sábado (2022-06-25), relatada como concluída em 2022-06-27, com contagens batendo em todas as tabelas.

A opção escolhida é, na essência, a coluna por clínica que o kickoff de 2019 havia descartado pelo risco de vazamento ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)); a ata de 2022 trata esse risco com o escopo global, os testes de isolamento e a criptografia por campo.

Esta decisão altera a [ADR-010](ADR-010-autenticacao-da-api-com-laravel-sanctum.md): a API deixa de usar o header `X-Clinica` e o `search_path`, e a clínica passa a ser a do dono do token (`9356b12`).

## Divergência entre as fontes sobre o motivo

- **Ata de 2022-05-20 (adotada):** o motivo é o deploy (tempo de migration e estado misto). A economia de RDS aparece só como "efeito colateral bem-vindo" citado pelo Thiago, com o registro explícito de que "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **`#geral`, 2023-10-17:** Helena afirma que "a unificação do banco foi pra economizar no RDS", e Thiago responde "sim, a conta caiu bastante depois disso".

Adotei a ata porque é contemporânea da decisão, foi escrita na reunião que a tomou, por um participante, e trata da pergunta "por quê" de forma direta, inclusive prevendo e negando a leitura de economia. A mensagem de 2023 é de um ano e meio depois, num contexto de montar slide para o conselho, e a resposta de Thiago confirma que a conta caiu (um efeito), não que esse tenha sido o motivo. As duas fontes concordam que houve economia; divergem só sobre ela ter motivado a decisão.

## Consequências

### Positivas

- Uma migration por deploy, para todas as clínicas de uma vez; sem estado misto.
- Menos conexões e metadados no banco.

### Negativas

- A separação física deixa de existir: uma consulta fora do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigações decididas: testes de isolamento entre clínicas e revisão obrigatória desses usos.
- A reescrita do enfileiramento de lembretes na unificação introduziu a comparação de horário em UTC que gerou lembretes 3 h adiantados até o hotfix de 2022-11-08 (`81c9949`).

## Evidências

- Commits: `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no schema public com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento entre clínicas), `827b1b7` (remove schema por clínica), `9356b12` (tenant identificado pelo dono do token), `e5cb391` (testes do middleware de tenant).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/arquitetura.md` (2022-05-20 12:30 e 2022-06-27 09:10); `contexto/slack/geral.md` (2022-11-08 e 2023-10-17 15:00 a 15:05).
