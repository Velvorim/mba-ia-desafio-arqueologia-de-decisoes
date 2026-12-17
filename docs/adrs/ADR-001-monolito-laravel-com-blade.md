# ADR-001: Monólito em PHP/Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
- **Relações:**
  - relates to [ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md) (a API do app foi colocada dentro deste mesmo monólito)

## Contexto

Em abril de 2019 o Horalis era um MVP com prazo de três meses, "inegociável", para três clínicas parceiras usarem em produção no começo de julho. O time técnico eram duas pessoas (Rafael e Juliana). As telas do MVP eram formulários e listagens (agenda, pacientes, marcação, lembretes, relatório simples).

## Opções consideradas

1. **Monólito PHP/Laravel com telas em Blade, sem front-end separado.**
2. **Back-end em Node com SPA em React.**

## Decisão

Opção 1. A ata do kickoff registra três motivos:

- o time domina PHP e Laravel e já entregou projetos assim;
- com três meses não há espaço para aprender stack nova nem para manter dois projetos (API + front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

A opção 2 foi descartada porque ninguém do time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado. Rafael registrou que "pode fazer sentido rever no futuro se houver app ou front mais rico". No primeiro dia o scaffolding de front-end do skeleton foi removido ("vamos de blade puro").

## Consequências

### Positivas

- Um único projeto para construir, revisar e publicar, compatível com o prazo do MVP.
- Sem build de JavaScript: cada tela é uma view Blade e o visual vem de CSS simples (`public/css/painel.css`).
- Quando o app do paciente chegou (2021), a API pôde nascer dentro do mesmo código, reaproveitando models e regras ([ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)).

### Negativas

- O painel continua sem front-end rico; qualquer interação mais dinâmica exige rever esta decisão, como o próprio Rafael ressalvou.
- Painel, API, fila e agendador compartilham o mesmo código e o mesmo deploy: uma release com problema afeta tudo (ver o postmortem de 2022-04-12).
- A ideia de "separar a agenda num microsserviço em 2020", registrada nos próximos passos do `docs/ARQUITETURA.md`, nunca se materializou no histórico; o sistema segue monólito no HEAD (Laravel 10, PHP 8.2).

## Evidências

- Commits: `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` (remove frontend do skeleton, "vamos de blade puro"), `40d1dc9` (upgrade para Laravel 10 e PHP 8.2, estado atual).
- Arquivos: `routes/web.php`, `resources/views/layouts/painel.blade.php`, `composer.json`, `docs/ARQUITETURA.md` (seção "Visão geral").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, item 2 ("Stack e forma de construir o sistema").
