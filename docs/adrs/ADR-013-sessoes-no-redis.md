# ADR-013: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (decisão); Thiago Fonseca e Juliana Prado (implementação)
- **Relações:**
  - depends on [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)
  - relates to [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

Com a segunda instância no balanceador (2021-08-09), houve reclamação de "gente sendo deslogada do nada": a sessão era a padrão do Laravel, em arquivo (`storage/framework/sessions`), e trocar de instância perdia a sessão. O mesmo problema de estado local afetava os anexos ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

## Opções consideradas

- Manter sessão em arquivo com uma instância só.
- Sessão no Redis que já existia (ElastiCache), por causa da fila ([ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)) (escolhido).
- **Needs Input:** não há registro de outras opções avaliadas (sessão em banco, sticky session no balanceador).

## Decisão

"no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael). O commit também passou o cache para Redis (`CACHE_DRIVER=redis`).

## Consequências

### Positivas

- Qualquer instância atende qualquer usuário logado; as duas instâncias voltaram em 2021-08-18.
- Nenhum serviço novo: reaproveita o Redis da fila.

### Negativas

- Fila, sessão e cache passam a depender do mesmo Redis (o postmortem de 2022 descreve "Redis gerenciado (ElastiCache) para fila e sessões").

## Evidências

- Commits: `4e96d46` (sessões no Redis; `SESSION_DRIVER` e `CACHE_DRIVER` de `file` para `redis`).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 10:46 a 11:13; 2021-08-18 08:50); `docs/ARQUITETURA.md` (seção "Autenticação", sessão em arquivo em 2019); `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões").
