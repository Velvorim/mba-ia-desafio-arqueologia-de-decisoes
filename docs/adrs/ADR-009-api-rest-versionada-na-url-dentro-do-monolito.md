# ADR-009: API REST versionada na URL (/api/v1) dentro do monólito para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Marcos Teixeira
- **Relações:**
  - relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Em fevereiro de 2021 foi fechado o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até ali tudo era Blade e não existia API. Um app de loja não permite forçar atualização: "tem paciente que vai ficar meses com a versão velha instalada".

O `docs/ARQUITETURA.md` de 2019 previa, nos próximos passos, um "App do paciente em React Native, consumindo uma API GraphQL". A discussão de 2021 não menciona GraphQL; ver Needs Input abaixo.

## Opções consideradas

1. **REST com a versão na URL** (/api/v1/...), proposta de Beatriz.
2. **REST com a versão no header**, levantada por Marcos, que perguntou se a versão no header não seria mais "correto".
3. **GraphQL**, apenas como plano no documento de 2019. **Needs Input:** não há registro de que tenha sido avaliado em 2021 nem de por que o plano foi abandonado.

## Decisão

REST, com a versão na URL, servido pelo mesmo monólito em `routes/api.php`. Motivos registrados: a versão na URL "é mais fácil de enxergar no log e de rotear. e no app é só a base url"; o contrato não pode quebrar: "se mudar muito, vira /api/v2 e a v1 continua viva até o pessoal atualizar". A API ficou dentro do próprio monólito, em `routes/api.php` ("a api mora no mesmo monolito", Rafael).

**Needs Input:** a fonte registra o fato, não o motivo de manter a API no monólito. O kickoff de 2019 dizia que a stack poderia ser revista "se houver app ou front mais rico"; não há registro de que essa revisão tenha sido feita nem de alternativas (serviço separado para a API, por exemplo).

## Consequências

### Positivas

- O app 3.0 (2023) continuou em /api/v1 sem precisar de v2; o upgrade para Laravel 10 não mudou nada "pra fora".
- Um único deploy entrega painel e API.

### Negativas

- A API compartilha deploy e banco com o painel: no incidente de 2022-04-12 o app recebeu erro 500 na rota GET /api/v1/agendamentos junto com o painel.
- O compromisso de não quebrar a v1 exige disciplina em cada mudança de payload; o contrato viveu num workspace do Postman fora do repositório (link quebrado em 2022-01-19).

## Evidências

- Commits: `4381c6b` (instala Sanctum), `e75f608` (login do paciente por token; as rotas passam a ter o prefixo v1), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1), `09c6423` (reagendamento pelo app).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 10:00 a 10:30; 2021-03-24; 2023-07-05; 2023-08-01); `docs/ARQUITETURA.md` (seção "Próximos passos").
