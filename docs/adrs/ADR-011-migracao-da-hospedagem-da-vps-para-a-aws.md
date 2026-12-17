# ADR-011: Migração da hospedagem da VPS para a AWS com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** **Needs Input** (o registro é de Rafael Lima; não se sabe quem participou da decisão)
- **Relações:** nenhuma declarada aqui. [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) depende desta decisão.

## Contexto

Até 2021 a produção rodava numa única VPS com nginx, PHP-FPM, PostgreSQL, Redis, worker e cron; o próprio Rafael cuidava do servidor e dos backups (houve disco em 85% por dumps velhos em 2020-05-06). Em 2020-02-12, ao escolher a fila, Rafael tinha dito: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".

O único registro da migração é posterior a ela: em 2021-06-07 Rafael anunciou que "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".

## Opções consideradas

- Manter a VPS.
- AWS com Postgres gerenciado (RDS) e Redis gerenciado (ElastiCache) (escolhido).
- **Needs Input:** as fontes não registram as alternativas avaliadas (outros provedores, outra VPS maior, outros serviços da AWS).

## Decisão

Mover a aplicação, o worker, o banco (RDS) e o Redis (ElastiCache) para a AWS e desligar a VPS em 2021-06-30. O script de deploy da VPS, o crontab e a configuração do supervisor foram removidos do repositório, o agendador passou a ter contêiner próprio, e a aplicação foi configurada para rodar atrás de balanceador.

**Needs Input:** o motivo da migração não está em nenhuma fonte. A conversa aconteceu fora dos canais exportados (o `contexto/LEIA-ME.md` avisa que há decisões que "aparecem só depois de tomadas"). Perguntas a fazer: por que sair da VPS em 2021? Custo, disponibilidade, operação manual de backups, escala? Por que AWS?

## Consequências

### Positivas

- Banco e Redis gerenciados; o backup deixa de ser feito à mão na VPS.
- Abriu caminho para duas instâncias atrás de balanceador (2021-08) e para o S3 ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

### Negativas

- A segunda instância expôs o estado preso à máquina (anexos e sessões em disco), o que exigiu [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e [ADR-013](ADR-013-sessoes-no-redis.md).
- A infraestrutura de produção (balanceador, instâncias, RDS, ElastiCache, bucket, role) não está descrita no repositório; não há IaC versionada aqui.
- O limite de conexões do RDS passou a ser preocupação (ata de 2022-05-20).

## Evidências

- Commits: `69b2887` (configuração para rodar atrás do load balancer), `cad4e26` (remove script de deploy da VPS, crontab e supervisor), `d93c79b` (scheduler em contêiner próprio).
- Arquivos: `scripts/deploy.sh` (no histórico até `cad4e26`), `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12 10:19; 2021-06-07 09:35); `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura").
