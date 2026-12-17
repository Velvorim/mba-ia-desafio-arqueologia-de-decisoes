# ADR-010: Autenticação da API com Laravel Sanctum (token opaco por dispositivo)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)
  - amended by [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto

A API do app do paciente ([ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)) precisava autenticar pacientes. Um requisito apareceu na discussão: poder derrubar o acesso quando "paciente perde o celular, clínica bloqueia o paciente".

## Opções consideradas

1. **JWT com o pacote jwt-auth (tymon)**, proposta de Beatriz (usava no emprego anterior). Juliana apontou que JWT stateless é difícil de revogar; as saídas seriam blacklist no cache ou token curto com refresh, o que Rafael resumiu como "a gente reinventa sessão em cima de jwt".
2. **Laravel Sanctum**: token opaco guardado no banco; "revogar é apagar a linha". Oficial do Laravel, "menos uma dependência de terceiro" (Beatriz).

## Decisão

Sanctum, com um token por dispositivo (`createToken` recebe o nome do dispositivo no login, rota POST /api/v1/auth/token).

Na implementação de 2021, a tabela `personal_access_tokens` ficava no schema da clínica; o app mandava o slug da clínica no login e no header `X-Clinica`, e o middleware de schema (`DefinirSchemaTenant`) ajustava o `search_path` antes do Sanctum. Esse ponto foi alterado pela unificação de 2022 ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)): na remoção dos schemas (`827b1b7`) o header passou a ser lido por um middleware próprio, `IdentificarTenantPorCabecalho`, e em seguida a clínica passou a ser identificada pelo dono do token (`9356b12`), com esse middleware removido.

## Consequências

### Positivas

- Revogação simples (apagar o registro do token), atendendo ao caso do celular perdido.
- Sem dependência de terceiros para autenticação.

### Negativas

- O token fica guardado no banco (é o que permite revogar, segundo Rafael), então a validação depende do banco.
- Em 2021 a tabela de tokens ficava no schema de cada clínica, o que obrigou o app a mandar a clínica no header `X-Clinica` em toda chamada; isso teve de ser refeito na unificação de 2022 (`9356b12`).

## Evidências

- Commits: `4381c6b` (instala Sanctum), `e75f608` (login do paciente por token, com header `X-Clinica`), `7e10085` (senha do app na ficha do paciente), `9356b12` (tenant identificado pelo dono do token).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 10:20 a 10:30 e 2021-02-18 15:12 a 15:20); `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção d, "ou do token, na API").
