# ADR-008: Lembretes por SMS via Twilio, atrás de uma interface de canal

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Marcos Teixeira, Juliana Prado
- **Relações:**
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)
  - relates to [ADR-004](ADR-004-envio-sincrono-de-lembretes-por-comando-agendado.md)
  - relates to [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto

Em março de 2020 seis clínicas relataram que "paciente não lê e-mail"; a Odonto Vila Mariana mediu faltas de 22% em fevereiro. As clínicas pediam SMS e, muitas, WhatsApp. Juliana avaliou que o WhatsApp oficial era "bem burocrático" e que SMS dava para fazer rápido.

## Opções consideradas

1. **Continuar só no e-mail**, melhorando texto e horário (24 h e 2 h antes), proposta de Marcos. Descartada: "o paciente não abre o e-mail, não é questão de horário" (Helena); "ficar só no e-mail não resolve as faltas" (Rafael).
2. **WhatsApp**: desejado pelas clínicas, adiado pela burocracia do canal oficial.
3. **SMS por provedor externo**: escolhido. Rafael: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro".

## Decisão

SMS via Twilio. Para não acoplar o job ao provedor e já deixar o WhatsApp preparado (pedido da Helena), o job não chama o Twilio direto: foi criada a interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail virou só uma implementação dela; o SMS é outra. A escolha do canal ficou "simples: um canal pra todo mundo, configurado no .env" (`LEMBRETES_CANAL`, com padrão `sms` desde `ecca671`). O SMS foi para produção nas três parceiras em 2020-03-16, com as demais previstas para a semana seguinte "se não aparecer problema".

## Consequências

### Positivas

- A interface permitiu acrescentar o WhatsApp em 2023: "quase não mexemos no job" e "a interface de 2020 se pagou" ([ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
- Um canal `log` para desenvolvimento foi plugado na mesma interface (`8e6ba6a`).

### Negativas

- Custo por mensagem ("uns centavos" por SMS em 2020; "caro por mensagem" em 2023).
- Dependência de um provedor externo: em 2024-03-11 o Twilio ficou instável (timeouts) e houve jobs presos e SMS repetidos.
- Telefone mal cadastrado passou a ser problema de entrega (`13eb367`, telefone sem DDD).
- Com o padrão passando a `sms`, o e-mail deixou de ser o canal dos lembretes; o `EmailCanal` ainda podia ser escolhido por `LEMBRETES_CANAL` até a cadeia de 2023 (`16d93d2`) e foi removido em `5b4aca3` (ver candidatos descartados no [índice](README.md)).

## Evidências

- Commits: `850b301` (interface de canal para os lembretes), `8aad430` (canal de SMS Twilio), `ecca671` (config dos lembretes no env, padrão `sms`), `4c4d6a8` (testes dos canais), `13eb367` (telefone sem DDD).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Canais/EmailCanal.php` (no histórico), `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 10:02 a 2020-03-16 11:47); `contexto/slack/geral.md` (2023-09-12, "a interface de 2020 se pagou").
