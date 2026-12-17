# Decisões arquiteturais da Horalis (2019–2025)

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). Cada ADR segue o MADR em português e cita os commits, arquivos e rastros em que se apoia. Onde as fontes não respondem, a ADR diz **Needs Input** em vez de supor.

Para o retrato do sistema como ele está hoje, leia o [HLD](../HLD.md) e os diagramas [C4](../c4/).

## Linha do tempo

| # | Data | Decisão | Status | Needs Input |
|---|------|---------|--------|-------------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | 2019-04-02 | Monólito em PHP/Laravel com telas em Blade | Accepted | — |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | 2019-04-02 | PostgreSQL como banco de dados | Accepted | motivo e alternativas |
| [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) | 2019-04-02 | Isolamento por um schema do Postgres por clínica | Superseded | — |
| [ADR-004](ADR-004-envio-sincrono-de-lembretes-por-comando-agendado.md) | 2019-06-04 | Envio síncrono de lembretes (e-mail) por comando agendado | Superseded | alternativas |
| [ADR-005](ADR-005-anexos-no-disco-local-do-servidor.md) | 2019-06-07 | Anexos no disco local do servidor | Superseded | motivo, alternativas e decisores |
| [ADR-006](ADR-006-sentry-para-rastreamento-de-erros.md) | 2019-09-10 | Sentry para rastreamento de erros | Accepted | motivo, alternativas e decisores |
| [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md) | 2020-02-12 | Fila no Redis com worker dedicado para lembretes | Accepted | — |
| [ADR-008](ADR-008-lembretes-por-sms-via-twilio-com-interface-de-canal.md) | 2020-03-10 | Lembretes por SMS via Twilio atrás da interface `CanalLembrete` | Accepted | — |
| [ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md) | 2021-02-17 | API REST versionada na URL (/api/v1) dentro do monólito | Accepted | motivo de ficar no monólito; abandono do GraphQL planejado |
| [ADR-010](ADR-010-autenticacao-da-api-com-laravel-sanctum.md) | 2021-02-17 | Autenticação da API com Laravel Sanctum | Accepted | — |
| [ADR-011](ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md) | 2021-06-07 | Migração da VPS para a AWS (RDS, ElastiCache) | Accepted | motivo, alternativas e decisores |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | 2021-08-10 | Anexos no S3 com URL pré-assinada | Accepted | outras alternativas |
| [ADR-013](ADR-013-sessoes-no-redis.md) | 2021-08-10 | Sessões do painel no Redis | Accepted | outras alternativas |
| [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md) | 2022-05-04 | Criptografia por campo de CPF e notas clínicas, com `cpf_hash` | Accepted | — |
| [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) | 2022-05-20 | Schema único com `tenant_id` e escopo global (registra divergência de motivo) | Accepted | — |
| [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) | 2023-09-12 | WhatsApp pela Cloud API como canal principal, com fallback para SMS | Accepted | demais decisores |

Em resumo: a fundação de 2019 (ADR-001 a 006), a escala dos lembretes em 2020 (007 e 008), o app do paciente e a ida para a AWS em 2021 (009 a 013), a mudança de multi-tenancy em 2022 (014 e 015) e o WhatsApp em 2023 (016). De 2024 a novembro de 2025 o histórico só tem manutenção, correções e refatorações internas; nenhuma delas passou nos 3 Es (ver a lista abaixo).

## Relações entre as ADRs

Cada seta corresponde a uma relação declarada nos metadados das ADRs (uma seta por par). As ADRs substituídas estão em cinza.

```mermaid
flowchart LR
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]
    ADR002["ADR-002<br/>PostgreSQL"]
    ADR003["ADR-003<br/>Schema por clínica"]
    ADR004["ADR-004<br/>Envio síncrono de lembretes"]
    ADR005["ADR-005<br/>Anexos no disco local"]
    ADR006["ADR-006<br/>Sentry"]
    ADR007["ADR-007<br/>Fila Redis + worker"]
    ADR008["ADR-008<br/>SMS Twilio + CanalLembrete"]
    ADR009["ADR-009<br/>API REST /api/v1"]
    ADR010["ADR-010<br/>Sanctum"]
    ADR011["ADR-011<br/>VPS para AWS"]
    ADR012["ADR-012<br/>Anexos no S3"]
    ADR013["ADR-013<br/>Sessões no Redis"]
    ADR014["ADR-014<br/>Criptografia por campo"]
    ADR015["ADR-015<br/>Schema único + tenant_id"]
    ADR016["ADR-016<br/>WhatsApp + fallback SMS"]

    ADR003 -->|depends on| ADR002
    ADR007 -->|supersedes| ADR004
    ADR008 -.->|relates to| ADR004
    ADR008 -.->|relates to| ADR007
    ADR009 -.->|relates to| ADR001
    ADR010 -->|depends on| ADR009
    ADR012 -->|supersedes| ADR005
    ADR012 -->|depends on| ADR011
    ADR012 -.->|relates to| ADR013
    ADR013 -->|depends on| ADR007
    ADR015 -->|supersedes| ADR003
    ADR015 -->|depends on| ADR014
    ADR015 -->|amends| ADR010
    ADR016 -->|amends| ADR008

    classDef superseded fill:#e5e7eb,stroke:#6b7280,color:#374151
    class ADR003,ADR004,ADR005 superseded
```

Leitura das setas: `supersedes` substitui a decisão de destino; `amends` altera parte dela; `depends on` só funciona com ela; `relates to` (tracejada) é relação técnica sem dependência. O par inverso (`superseded by`, `amended by`) está nos metadados da ADR de destino.

## Notas de julgamento

- **ADR-008** registra junto a escolha do SMS via Twilio e a interface `CanalLembrete` porque, na fonte, são uma única resposta do Rafael ao mesmo problema ("o job não chama o Twilio direto") e entraram juntas (`850b301`, `8aad430`); separar daria uma ADR de padrão de código sem decisão própria.
- **ADR-013** é uma troca de configuração no código (`SESSION_DRIVER=redis`), mas passa nos 3 Es: é estrutural (tira estado da instância e permite escalar horizontalmente), evidente (resolveu um incidente com usuários deslogados) e estável (vigente desde 2021).

## Candidatos avaliados que não viraram ADR

Critério do curso (regra dos 3 Es): a decisão precisa ser **estrutural** (afeta como o sistema é construído ou integrado), **evidente** (alguém vai precisar entender o porquê no futuro) e **estável** (dura meses ou anos). Provas de conceito, formatadores, bugs/hotfixes, ajustes operacionais e refatorações internas de baixo impacto ficam de fora.

| Candidato | Evidência | Por que não é ADR |
|-----------|-----------|-------------------|
| Busca de pacientes com Laravel Scout + Meilisearch (2023) | `a08461f`, `0494bd3`, `8629f57`, revertidos em `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Falha em **estável**: foi um teste de duas semanas ("ok, mas é teste. duas semanas e a gente decide"), revertido na íntegra. Prova de conceito não é ADR, nem como Rejected; o resultado está registrado no Slack. |
| Troca do php-cs-fixer pelo Pint (2023) | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | Falha em **estrutural**: formatador de código não muda como o sistema é construído ou integrado. É assunto de guideline de engenharia. |
| Upgrades de Laravel e PHP (5.8 → 6 → 8 → 9 → 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05: "nada, só dependência") | Falha em **estrutural**: manutenção de versão dentro da mesma stack, sem mudar a arquitetura nem contratos. A escolha da stack está na [ADR-001](ADR-001-monolito-laravel-com-blade.md). |
| Lembretes saindo 3 h adiantados (2022) | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | Bug e hotfix (comparação de horário em UTC). Vai para registro de incidente/changelog; a consequência está citada na [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md). |
| Timeout, tries e backoff do job de lembrete (2024) | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | Ajuste operacional de configuração depois de uma instabilidade do Twilio. Falha em **estrutural**; está citado como consequência na [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md). |
| Remoção do canal de e-mail dos lembretes (2023) | `5b4aca3`; `ecca671` (padrão `sms` desde 2020) | Não há decisão nova: o e-mail deixou de ser o canal em 2020 ([ADR-008](ADR-008-lembretes-por-sms-via-twilio-com-interface-de-canal.md)) e desde 2023-09 a cadeia é WhatsApp e SMS ([ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)). O commit remove código morto; falha em **evidente**. |
| Evento `AgendamentoStatusAlterado` com listeners (2022–2023) | `8aad4ed`, `9c5c3ab`, `3f24942` | Falha em **estrutural**: usa o dispatcher de eventos do próprio Laravel, síncrono e dentro do mesmo processo, sem broker nem contrato externo. Padrão local de código, sem rastro de discussão. |
| Extração do serviço de disponibilidade (2025) | `e3b2252`, `a09664a`, `8cd4f7d` | Refatoração interna de baixo impacto (o mesmo cálculo passa a ser compartilhado por painel e API). Falha em **estrutural**. |
| Microsserviço de agenda e API GraphQL planejados em 2019 | `fd9a487`; `docs/ARQUITETURA.md` ("Próximos passos") | Nunca foi decidido nem implementado: é plano, e o histórico mostra o contrário (monólito e REST). Falha em **estável**. O abandono do GraphQL está como Needs Input na [ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md). |
| Janelas de deploy (nada de deploy na sexta, depois das 20h, congelamento de fim de ano) | `contexto/slack/arquitetura.md` (2020-02-14, 2022-12-15); `contexto/slack/geral.md` (2024-12-13); `docs/postmortems/2022-04-12-deploy-travado.md` (ações) | Regra de processo operacional, não de arquitetura. Falha em **estrutural**. |
| Ambiente de desenvolvimento: entrypoint que espera o Postgres e roda migrate/seed, remoção do MailHog, tags fixas | `eff7ee9`, `9ca4b39`, `989d7cc`; `contexto/slack/arquitetura.md` (2025-03-11) | Conveniência do ambiente local; não muda o sistema em produção. Falha em **estrutural**. |
