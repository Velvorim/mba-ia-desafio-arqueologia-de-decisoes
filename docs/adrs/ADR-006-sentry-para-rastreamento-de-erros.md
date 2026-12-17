# ADR-006: Sentry para rastreamento de erros da aplicação

- **Status:** Accepted
- **Data:** 2019-09-10
- **Decisores:** Rafael Lima (autor do commit); **Needs Input** sobre quem mais participou
- **Relações:** nenhuma.

## Contexto

Dois meses depois do MVP entrar em produção (julho de 2019), o projeto ganhou a integração com o Sentry. O commit tem só o título "sentry" e não há discussão sobre o assunto em nenhum dos rastros exportados. O `#geral` anterior a 2022 não foi exportado (`contexto/slack/geral.md` explica que o recorte começa em 2022).

## Opções consideradas

- Sentry, via o pacote sentry-laravel (escolhido).
- **Needs Input:** nenhuma alternativa aparece nas fontes. Falta saber se houve comparação com outra ferramenta ou com o log em arquivo puro.

## Decisão

Reportar exceções ao Sentry: `app/Exceptions/Handler.php` passou a enviar as exceções reportáveis (`captureException`), com DSN em `SENTRY_LARAVEL_DSN`.

**Needs Input:** o motivo não está registrado. Pergunta a fazer ao Rafael Lima: por que o Sentry e o que motivou a adoção em setembro de 2019 (algum incidente, pedido de clínica, prática anterior)?

## Consequências

### Positivas

- No incidente de 2022-04-12 o Sentry detectou o problema em dois minutos e agrupou os erros por mensagem, deixando claro que faltava a coluna (postmortem, "O que funcionou").
- Continua no HEAD (sentry-laravel 4 desde `4e03756`), com `SENTRY_TRACES_SAMPLE_RATE` disponível.

### Negativas

- Até o postmortem de 2022 não havia alerta por volume de erro; a ação "Alerta no Sentry quando um mesmo erro passar de 500 eventos em 5 minutos" foi criada lá.
- Dependência de um serviço externo para a principal visibilidade de erros; o repositório não mostra métricas nem tracing próprios além disso.

## Evidências

- Commits: `2bc64ae` (sentry), `4e03756` (sentry-laravel 4).
- Arquivos: `config/sentry.php`, `app/Exceptions/Handler.php`, `composer.json`, `.env.example`.
- Rastros: `docs/postmortems/2022-04-12-deploy-travado.md` ("Sentry para erros", linha do tempo das 10h14, "O que funcionou" e ações).
