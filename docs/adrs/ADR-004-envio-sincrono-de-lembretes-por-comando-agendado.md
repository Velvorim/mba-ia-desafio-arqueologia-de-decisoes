# ADR-004: Envio síncrono de lembretes por um comando agendado

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Rafael Lima, Juliana Prado
- **Relações:**
  - superseded by [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)
  - relates to [ADR-008](ADR-008-lembretes-por-sms-via-twilio-com-interface-de-canal.md) (que depois trocou o canal, e-mail, por SMS)

## Contexto

O escopo do MVP incluía "lembrete do atendimento para o paciente por e-mail". A ata do kickoff registra "Lembretes: comando agendado no cron (detalhes com a Juliana)" e "Envio de e-mail: SMTP do provedor da VPS por enquanto". O sistema atendia três clínicas.

## Opções consideradas

- Comando agendado (`lembretes:enviar`) que envia os e-mails dentro da própria execução (escolhido).
- **Needs Input:** as fontes não registram alternativas avaliadas em 2019 (por exemplo, fila desde o início). A única justificativa da forma síncrona é a frase de Rafael em 2019-06-03: "por enquanto síncrono mesmo, são 3 clínicas".

## Decisão

Enviar os lembretes dentro da própria execução de um comando agendado. O canal era o e-mail (escopo do MVP), mas o que esta ADR registra é a forma de execução. Comando `lembretes:enviar`, agendado no `app/Console/Kernel.php` a cada 10 minutos (cron do servidor chamando `schedule:run`). Ele percorre as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora pelo SMTP configurado e grava `lembrete_enviado_em`. O motivo registrado é o volume pequeno (3 clínicas), com caráter declaradamente provisório ("por enquanto").

## Consequências

### Positivas

- Simples de construir e operar com três clínicas; rodava em cerca de 20 segundos.

### Negativas

- Com o crescimento, a execução passou a levar 14 minutos (2020-02-10), mais que o intervalo de 10 minutos; execuções sobrepostas pegavam os mesmos agendamentos e pacientes recebiam o lembrete duas ou três vezes.
- Uma conexão SMTP por e-mail e o SMTP lento da VPS à tarde deixavam o tempo imprevisível.
- Substituída pela fila com worker dedicado ([ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)); o lembrete continuou por e-mail, agora dentro do job, até o SMS entrar em 2020-03-16 ([ADR-008](ADR-008-lembretes-por-sms-via-twilio-com-interface-de-canal.md)).

## Evidências

- Commits: `2187466` (lembrete de consulta por e-mail), `4115d91` (não mandar lembrete para agendamento cancelado), `136dc02` (testes do comando), `d79772d` (o comando vira `lembretes:enfileirar`).
- Arquivos: `app/Console/Commands/EnviarLembretes.php` e `app/Mail/LembreteConsulta.php` (no histórico), `app/Console/Kernel.php`, `docs/ARQUITETURA.md` (seção "Lembretes").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (itens 1 e 2); `contexto/slack/arquitetura.md` (2019-06-03 15:40 a 15:42 e 2020-02-11).
