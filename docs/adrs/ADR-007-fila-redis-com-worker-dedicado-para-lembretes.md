# ADR-007: Fila no Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-004](ADR-004-envio-sincrono-de-lembretes-por-comando-agendado.md)
  - relates to [ADR-008](ADR-008-lembretes-por-sms-via-twilio-com-interface-de-canal.md)

## Contexto

Em fevereiro de 2020 o comando síncrono de lembretes ([ADR-004](ADR-004-envio-sincrono-de-lembretes-por-comando-agendado.md)) levava 14 minutos, mais que o intervalo de 10 minutos do agendamento; execuções sobrepostas mandavam o mesmo lembrete duas ou três vezes. O `withoutOverlapping` sozinho foi descartado como solução: "resolve a duplicação, não o tempo".

## Opções consideradas

1. **Fila com driver `database`**: o mais fácil, não precisa subir nada novo. Descartada por Rafael: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres, "que já fica apertado na VPS de tarde"; e havia a dúvida de em qual schema a tabela ficaria (ver [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)).
2. **Amazon SQS**: descartada porque o Horalis não estava na AWS: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".
3. **Redis**: um contêiner leve na VPS, com o worker num contêiner separado.

## Decisão

Opção 3: Redis + worker dedicado. O comando vira `lembretes:enfileirar`, que só seleciona os lembretes que devem sair e despacha um job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá". O `withoutOverlapping` entra junto no agendamento, e um lock no cache por agendamento evita despachar o mesmo lembrete duas vezes.

## Consequências

### Positivas

- O enfileiramento passou a rodar em 3 segundos e as reclamações de duplicado pararam (2020-02-17 e 2020-02-18).
- Jobs que falham ficam na fila e podem ser reprocessados (`failed_jobs`, `queue:retry`), o que foi usado no incidente de 2022-04-12.
- O Redis introduzido aqui foi depois reaproveitado para sessão e cache ([ADR-013](ADR-013-sessoes-no-redis.md)).

### Negativas

- Mais dois componentes para operar: Redis e o contêiner `worker` (com supervisor na VPS; no HEAD, `queue:work` no compose).
- Exige calibrar timeout do job, timeout do worker e `retry_after`; em 2024-03-11 o desalinhamento entre eles (job 120 s, worker 60 s) fez jobs voltarem à fila depois de o SMS já ter saído, ajustado em `83763e2`.
- Em deploys com migration, falhas de jobs se acumulam enquanto o banco está em estado misto (postmortem de 2022-04-12).

## Evidências

- Commits: `e4cf1d5` (redis e worker no docker-compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `6252025` (tabela de failed jobs), `8142e75` (evita lembrete duplicado na fila), `83763e2` (timeout, tries e backoff).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18; 2024-03-12).
