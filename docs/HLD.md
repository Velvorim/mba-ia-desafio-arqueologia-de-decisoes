# HLD: Horalis (estado no HEAD)

Retrato da Horalis como está no HEAD do repositório, conferido no código (`app/`, `routes/`, `config/`, `database/migrations/`, `docker-compose.yml`, `docker/`). Onde uma afirmação depende só dos rastros (produção na AWS, por exemplo), isso está dito. Cada escolha com ADR vigente aponta para ela; o histórico das decisões está em [docs/adrs](adrs/README.md) e os diagramas em [docs/c4](c4/).

> O `docs/ARQUITETURA.md` é de julho de 2019 e está **desatualizado**: descreve schema por clínica, lembrete síncrono por e-mail, anexos em disco e sessão em arquivo, coisas que não existem mais. Ele não foi alterado (restrição do desafio); este HLD o substitui como retrato atual.

## 1. Objetivo técnico

Oferecer a clínicas (900 ativas em 2025-02, segundo `contexto/slack/geral.md`) um sistema multi-tenant de agendamento com:

- painel web para a equipe da clínica (agenda por profissional, agendamentos, pacientes, anexos, lista de espera);
- API REST estável para o app do paciente, que não pode ser forçado a atualizar;
- lembretes automáticos de consulta com até 24 h de antecedência, pelo canal com melhor leitura disponível para o paciente;
- isolamento lógico dos dados de cada clínica e proteção de dados sensíveis (CPF e notas clínicas) exigida pela LGPD.

## 2. Arquitetura geral

Monólito Laravel 10 / PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)), entregue como uma imagem que roda em três papéis: aplicação web (PHP-FPM atrás de nginx), worker de filas e agendador. Estado compartilhado fica fora das instâncias: PostgreSQL ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)), Redis ([ADR-007](adrs/ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-013](adrs/ADR-013-sessoes-no-redis.md)) e S3 ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

```
Equipe (navegador) ──HTTPS──┐
App do paciente ──HTTPS/JSON┴─> nginx ──FastCGI──> Aplicação (PHP-FPM) ──> PostgreSQL
                                                        │  ├──> Redis (sessão, cache)
                                                        │  └──> S3 (anexos, URL pré-assinada)
Agendador (schedule:work) ── lembretes:enfileirar ──> Redis (fila notificacoes)
Worker (queue:work) <── Redis ──> WhatsApp Cloud API / Twilio SMS
Aplicação e worker ──> Sentry
```

**Containers** (todos no `docker-compose.yml` de desenvolvimento): `nginx`, `app`, `worker`, `scheduler`, `postgres`, `redis`, `s3` (S3Mock em dev). Ver [C2](c4/horalis-c2.puml).

**Produção** (segundo os rastros, não versionada no repositório): AWS desde 2021-06 ([ADR-011](adrs/ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md)), com duas instâncias da aplicação atrás de um balanceador, contêiner de worker, RDS PostgreSQL, ElastiCache Redis e Sentry (`docs/postmortems/2022-04-12-deploy-travado.md`), além do bucket S3 privado (`contexto/slack/arquitetura.md`, 2021-08-10). Não há IaC, pipeline de deploy nem manifesto de produção no repositório; segundo o postmortem de 2022, o deploy é feito por pipeline que atualiza o código nas instâncias, roda as migrations (na época `tenants:migrate`; depois da [ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md), o `migrate` padrão) e reinicia o worker.

## 3. Componentes

Ver [C3](c4/horalis-c3.puml).

| Componente | Onde | Responsabilidade |
|------------|------|------------------|
| Rotas do painel | `routes/web.php` | Login por sessão, agenda, agendamentos (criar, mudar status), anexos, pacientes (lista, cadastro, busca por CPF, ficha), profissionais, lista de espera, `/health`. |
| Rotas da API v1 | `routes/api.php` | `POST /api/v1/auth/token`, `GET /horarios`, `GET/POST /agendamentos`, `DELETE /agendamentos/{id}` ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)). |
| Tenancy | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | `IdentificarTenant` define a clínica do usuário autenticado no `TenantContext`; `BelongsToTenant`/`TenantScope` filtram e preenchem `tenant_id` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). |
| Autenticação | `config/auth.php`, `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php` | Equipe: guard `web` com sessão no Redis. Paciente: token Sanctum por dispositivo ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-laravel-sanctum.md)). |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres, conflito entre agendamentos, bloqueios e feriados (`config/feriados.php`); usado pelo painel e pela API. |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no disco `s3` em `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}` e gera URL temporária de 10 min ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). |
| Criptografia | `app/Criptografia/HashCpf.php`, casts `encrypted` em `Paciente` e `Agendamento` | CPF e notas clínicas cifrados; `cpf_hash` (HMAC-SHA256) para busca ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Ao mudar status: log da mudança e marcação (`avisado_em`) das entradas da lista de espera quando há cancelamento. |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Enfileira e envia lembretes pela cadeia WhatsApp → SMS ([ADR-007](adrs/ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-008](adrs/ADR-008-lembretes-por-sms-via-twilio-com-interface-de-canal.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)). |
| Comandos de operação | `app/Console/Commands/` | `relatorios:faltas {clinica} --mes=` (manual) e `pacientes:criptografar` (conversão de 2022). |
| Erros | `app/Exceptions/Handler.php`, `config/sentry.php` | Reporte ao Sentry ([ADR-006](adrs/ADR-006-sentry-para-rastreamento-de-erros.md)). |

## 4. Fluxo das principais requisições

**Painel, criar agendamento.** Navegador → nginx → PHP-FPM → middleware `web` (sessão no Redis, CSRF) → `auth` → `tenant` (`IdentificarTenant` põe a clínica do usuário no `TenantContext`) → `AgendamentoController@store` valida e consulta `Disponibilidade` (conflito, bloqueio, feriado) → grava `agendamentos` com `tenant_id` preenchido pela trait; `notas_clinicas` vai cifrada. Mudar status chama `Agendamento::alterarStatus`, que dispara `AgendamentoStatusAlterado` para os listeners.

**App, login e marcação.** `POST /api/v1/auth/token` com e-mail, senha, slug da clínica e nome do dispositivo → o controller ativa a clínica do slug, procura o paciente dentro dela, confere a senha e emite um token Sanctum. Chamadas seguintes: `Authorization: Bearer` → `auth:sanctum` → `tenant` (clínica do paciente dono do token) → `HorarioController` / `AgendamentoController` (marcar, reagendar com `reagendar_de`, cancelar), com resposta por `AgendamentoResource`. Limite de 60 req/min por usuário ou IP.

**Anexo.** Upload: `POST /agendamentos/{id}/anexos` (pdf, jpg, png, txt, até 10 MB) → S3. Download: `GET /anexos/{id}` → a aplicação confere login e clínica e redireciona para uma URL pré-assinada de 10 min; o arquivo sai direto do S3.

**Lembrete.** O agendador roda `lembretes:enfileirar` a cada 10 min (`withoutOverlapping`). Para cada clínica, calcula "agora" no fuso dela (`Tenant::agora()`), seleciona agendamentos `agendado`/`confirmado` sem `lembrete_enviado_em` nas próximas 24 h e, se `Cache::add("lembretes:enfileirado:{id}")` ganhar a trava (1 h), despacha `EnviarLembreteAgendamento` na fila `notificacoes`. O worker (`--tries=3 --timeout=60`; job com `timeout=30`, `backoff=[30,120,300]`) recarrega o agendamento, ignora se já não estiver ativo ou já tiver lembrete, monta a mensagem (com link de teleconsulta, se houver) e chama `CanalComFallback`: WhatsApp Cloud API se `aceita_whatsapp`, senão ou em caso de falha, SMS via Twilio. Sucesso grava `lembrete_enviado_em`.

## 5. Modelo de dados (alto nível)

Um único schema (`public`) no PostgreSQL ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).

| Tabela | Conteúdo | Observações |
|--------|----------|-------------|
| `tenants` | Clínicas: nome, `slug`, `timezone` | Coluna `schema` removida em 2022. |
| `users` | Equipe: nome, e-mail, senha, `papel` (admin, recepcao, profissional), `tenant_id` | Login do painel. |
| `profissionais`, `servicos`, `disponibilidades`, `bloqueios` | Agenda | `tenant_id` em todas. |
| `pacientes` | Nome, `cpf` (cifrado), `cpf_hash`, telefone, e-mail, senha do app, `aceita_whatsapp` | Único por (`tenant_id`, `email`). |
| `agendamentos` | Paciente, profissional, serviço, início, fim, status (agendado, confirmado, cancelado, faltou, realizado), `convenio`, `link_teleconsulta`, `notas_clinicas` (cifrada), `lembrete_enviado_em` | |
| `anexos` | Caminho no S3, nome original, tipo, tamanho | |
| `lista_espera` | Paciente, profissional opcional, data desejada, `avisado_em` | |
| `personal_access_tokens` | Tokens Sanctum (polimórfico, paciente) | `expires_at` existe, expiração desligada. |
| `failed_jobs` | Jobs que esgotaram as tentativas | Reprocessáveis com `queue:retry`. |

Fora do Postgres: fila, sessões e cache no Redis; arquivos no S3.

## 6. Interfaces públicas

- **Painel web** (HTML, sessão por cookie): rotas em `routes/web.php`.
- **API REST v1** (`/api/v1`, JSON, Bearer Sanctum), contrato que não pode quebrar enquanto houver app antigo instalado; mudança incompatível vira `/api/v2` ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)). O contrato detalhado vive num workspace do Postman fora do repositório (rastro de 2021-02-22).
- **`GET /health`**: `{"status":"ok"}`, sem checar dependências.
- **Saídas para terceiros**: Meta Graph API (`graph.facebook.com/{versão}/{phone_number_id}/messages`, template `lembrete_consulta`), Twilio (`api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`), Sentry.
- **Linha de comando**: `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar`, além do `migrate` padrão.

## 7. Escalabilidade

- **Aplicação sem estado local**: sessão no Redis e anexos no S3 permitem várias instâncias atrás do balanceador (duas em produção, segundo os rastros) ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](adrs/ADR-013-sessoes-no-redis.md)).
- **Migrations em tempo constante** em relação ao número de clínicas: uma execução de `migrate` para todas ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). Índices em tabelas grandes continuam podendo travar o deploy.
- **Lembretes**: o enfileiramento é leve (só ids) e o envio escala com o número de workers; o gargalo passa a ser os provedores externos e o limite de mensagens deles.
- **Banco único** concentra todas as clínicas: crescimento é vertical (RDS) e o limite de conexões já foi preocupação em 2022. Não há réplica de leitura nem particionamento no código.
- **Agendador** deve rodar em uma única instância; o `withoutOverlapping` usa o cache (Redis) como trava.

## 8. Segurança

- **Isolamento entre clínicas** lógico, por `tenant_id` e escopo global, com testes de isolamento em `tests/Feature/Tenancy/` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis**: `cpf` e `notas_clinicas` cifrados pela aplicação (`APP_KEY`); busca por CPF via HMAC com `CPF_HASH_KEY` separada ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). Criptografia de disco do RDS e bucket com criptografia e bloqueio de acesso público (rastros).
- **Autenticação**: sessão para a equipe; tokens Sanctum revogáveis por dispositivo para pacientes ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-laravel-sanctum.md)); senhas com cast `hashed`.
- **Anexos**: bucket privado, acesso só por URL pré-assinada de 10 min gerada após login; upload restrito por tipo e tamanho.
- **API**: rate limit de 60 req/min; cancelar agendamento de outro paciente devolve 404 (`c982411`).
- **Segredos** via variáveis de ambiente (arquivo .env fora do git); o `.env.example` traz só valores de desenvolvimento.

## 9. Observabilidade

- **Erros**: Sentry na aplicação e no worker ([ADR-006](adrs/ADR-006-sentry-para-rastreamento-de-erros.md)); `SENTRY_TRACES_SAMPLE_RATE=0` no exemplo (tracing desligado por padrão). O alerta por volume (500 eventos em 5 min) é ação do postmortem de 2022 e é configurado no Sentry, fora do repositório.
- **Logs**: canal `stderr` no `.env.example`; registros estruturados de mudança de status, avisos à lista de espera e falha por canal de lembrete (`paciente_id`, erro).
- **Filas**: `failed_jobs` para jobs esgotados; não há painel de filas (Horizon) nem métrica de fila no código.
- **Saúde**: `/health` responde sem testar banco, Redis ou S3; no compose, o healthcheck do contêiner `app` só confere o arquivo criado após migrate e seed.
- Não há métricas de negócio (lembretes enviados por canal, taxa de fallback) além do log.

## 10. Riscos

Riscos que enxerguei no código e nas fontes. Não são decisões; ficam aqui para quem for decidir.

1. **Escopo de tenant "fail-open".** `TenantScope` só filtra quando há tenant no `TenantContext`. Em comandos e jobs não há contexto, então qualquer consulta Eloquent ali não é filtrada. O enfileirador filtra `tenant_id` à mão e o job busca por id, mas um código novo no worker pode ler dados de todas as clínicas sem perceber.
2. **Divergência entre ata e código no worker.** A ata de 2022-05-20 previa que "os jobs carregam o `tenant_id` no payload"; o `EnviarLembreteAgendamento` carrega só `agendamentoId` e não ativa a clínica. Funciona hoje pelo motivo do item 1, mas não é o que foi combinado.
3. **`TenantContext` é singleton** num processo de longa duração (worker). Se algum job passar a chamar `definir()` sem `limpar()`, o tenant vaza para os jobs seguintes; é o mesmo risco que fez a ata descartar RLS com pool de conexões.
4. **Papéis não aplicados.** `users.papel` (admin, recepção, profissional) existe e aparece no layout, mas nenhuma rota, middleware ou policy confere o papel: qualquer usuário da clínica acessa tudo do painel, inclusive notas clínicas.
5. **Tokens Sanctum sem expiração** (`config/sanctum.php`, `expiration => null`). Revogação depende de ação manual.
6. **Redis como ponto único** de fila, sessão, cache e travas: uma falha derruba login e lembretes juntos. As travas (`withoutOverlapping`, `Cache::add`) somem num restart, com risco de lembrete duplicado (já mitigado por `lembrete_enviado_em` no job).
7. **Envio sem idempotência no provedor.** Se o WhatsApp/SMS sair e o job falhar antes de gravar `lembrete_enviado_em`, a nova tentativa envia de novo (aconteceu em 2024-03-11 com outra configuração de timeout).
8. **Margem curta na cadeia de canais**: cada chamada HTTP tem timeout de 10 s (`WhatsAppCloud`, `SmsTwilio`) e o job tem 30 s. WhatsApp + SMS cabem hoje; um terceiro canal na cadeia ou um aumento desses timeouts deixaria de caber, e o worker mataria o job no meio da cadeia.
9. **Lista de espera não avisa ninguém.** `AvisarListaEspera` só grava `avisado_em` e escreve no log; o nome sugere notificação ao paciente que o código não faz.
10. **Deploy com migration pesada** continua arriscado: código novo publicado antes da migration e índices em tabelas grandes podem travar ou quebrar o painel (lições do postmortem de 2022); as janelas de deploy são regra de processo, não de pipeline.
11. **Documentação desatualizada.** `docs/ARQUITETURA.md` descreve a arquitetura de 2019 como atual; agentes e pessoas novas que o leiam vão partir de premissas erradas (schema por clínica, `tenants:migrate`, e-mail, disco local).
12. **Infraestrutura de produção fora do repositório.** Balanceador, instâncias, RDS, ElastiCache, bucket, role e alertas não estão versionados; a única descrição está em rastros de 2021–2022.
13. **Chave de criptografia.** Perder ou rotacionar a `APP_KEY` sem reprocessar torna `cpf` e `notas_clinicas` ilegíveis; não há comando de rotação no repositório.
14. **Itens da DPO sem evidência de conclusão**: atualização do RIPD e restrição/registro do acesso direto ao banco de produção.
