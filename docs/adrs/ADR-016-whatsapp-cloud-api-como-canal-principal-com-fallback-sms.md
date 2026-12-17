# ADR-016: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (anúncio), Juliana Prado (avaliação dos BSPs), Marcos Teixeira (implementação); **Needs Input** sobre quem mais participou da decisão
- **Relações:**
  - amends [ADR-008](ADR-008-lembretes-por-sms-via-twilio-com-interface-de-canal.md)

## Contexto

Desde 2020 as clínicas pediam WhatsApp ([ADR-008](ADR-008-lembretes-por-sms-via-twilio-com-interface-de-canal.md)). Em julho e agosto de 2023 houve um piloto com 40 clínicas: as faltas caíram de 18% para 11%. O SMS "é caro por mensagem e paciente lê muito menos que whatsapp".

## Opções consideradas

1. **Ficar só no SMS.** Descartada: o SMS é o "18%" do piloto, caro por mensagem e menos lido.
2. **WhatsApp por um BSP (intermediário).** Dois BSPs foram olhados; descartados porque "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente".
3. **WhatsApp direto pela Cloud API da Meta.** Escolhida: "template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete".

## Decisão

A partir de 2023-09-12, o WhatsApp é o canal principal em todas as clínicas e o SMS fica de fallback. O WhatsApp só vai para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS. Implementação: mais uma implementação de `CanalLembrete` (`WhatsAppCloud`) e uma cadeia (`CanalComFallback`, montada por `FabricaDeCanais` a partir de `lembretes.canais = ['whatsapp', 'sms']`). O aceite fica no cadastro do paciente no painel.

Isto altera a [ADR-008](ADR-008-lembretes-por-sms-via-twilio-com-interface-de-canal.md): o canal deixa de ser único e escolhido por variável de ambiente (`LEMBRETES_CANAL`); o SMS via Twilio continua, mas como segundo canal da cadeia.

## Consequências

### Positivas

- Faltas de 18% para 11% nas clínicas do piloto.
- Quase não foi preciso mexer no job, graças à interface de 2020.
- Sem intermediário adicional guardando dado de paciente.

### Negativas

- Dois provedores externos no caminho do lembrete (Meta e Twilio), cada um com suas credenciais (`WHATSAPP_TOKEN`, `TWILIO_SID`/`TWILIO_TOKEN` no `.env.example`).
- Depende de template aprovado na Meta e do aceite (`aceita_whatsapp`) do paciente; o aceite no app ficou para uma versão seguinte.

## Evidências

- Commits: `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12 10:00 a 10:32).
