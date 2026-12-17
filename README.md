# Arqueologia de Decisões: Horalis

Reconstrução das decisões arquiteturais da Horalis (2019–2025) e do retrato da arquitetura de hoje, a partir do código, do histórico do git e dos rastros exportados pela tech lead. Tudo o que está aqui foi conferido contra uma fonte; o que as fontes não respondem está marcado como **Needs Input**.

Enunciado original do desafio: [README do repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md) (commit `683762f`).

## Como navegar a entrega

Ordem sugerida de leitura:

1. **[docs/adrs/README.md](docs/adrs/README.md)**: índice das 16 ADRs, linha do tempo, grafo de relações (Mermaid) e os 11 candidatos avaliados que não viraram ADR, com a justificativa pela regra dos 3 Es.
2. **ADRs**, em ordem: [ADR-001](docs/adrs/ADR-001-monolito-laravel-com-blade.md) a [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md). As que mostram melhor o método:
   - [ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md): substituição do schema por clínica, com a **divergência** entre a ata (motivo: deploy) e o Slack de 2023 (motivo: economia de RDS);
   - [ADR-011](docs/adrs/ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md) e [ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md): decisões evidentes no código cujo porquê nenhuma fonte registra (**Needs Input**).
3. **[docs/HLD.md](docs/HLD.md)**: a Horalis como está no HEAD (objetivo, arquitetura, componentes, fluxos, dados, interfaces, escalabilidade, segurança, observabilidade e 14 riscos).
4. **[docs/c4/](docs/c4/)**: [C1 contexto](docs/c4/horalis-c1.puml), [C2 containers](docs/c4/horalis-c2.puml) e [C3 componentes da aplicação](docs/c4/horalis-c3.puml), em PlantUML com a biblioteca C4.

```
.
├── README.md                  (este arquivo)
└── docs/
    ├── adrs/
    │   ├── README.md          índice, linha do tempo, grafo, candidatos descartados
    │   └── ADR-001 ... ADR-016
    ├── HLD.md
    └── c4/
        ├── horalis-c1.puml
        ├── horalis-c2.puml
        └── horalis-c3.puml
```

Nada fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e deste README foi alterado. Onde uma fonte está errada ou velha (o `docs/ARQUITETURA.md` de 2019, por exemplo), isso está registrado na ADR ou no HLD, e a fonte ficou como estava.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (modelo Claude Opus 5.5) | Ferramenta principal. Com acesso ao terminal, leu o `git log` completo, os diffs dos commits-chave, o código do HEAD e os rastros; montou a lista de decisões; escreveu os rascunhos de ADR, o HLD e os diagramas; rodou os verificadores. |
| **Prompts do plugin `adrs-management`** ([claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place)) | Referência de método (mapear → identificar → gerar → linkar). Não rodei o plugin como está: adaptei as regras para o formato pedido (status em inglês, `Needs Input`, data `AAAA-MM-DD`, commits citados) e removi o que levaria a inventar (ver "Erros da IA"). |
| **Prompt do plugin `diagrams-generator` (C4)** | Referência de estrutura C4. Como não existe FDD neste repositório, a entrada dada no lugar foi o `docker-compose.yml`, as rotas, o `app/` do HEAD e o HLD já conferido. |
| **Notas das aulas** (módulo Design Docs) | Fonte das regras: status e relações do MADR, quando usar/não usar ADR, regra dos 3 Es, seções do HLD. |
| **Scripts de verificação** (escritos com a IA, rodados localmente) | Um script Python que faz as checagens do avaliador nas ADRs (nome, numeração, ordem de datas, status, seções, `git cat-file -e` em cada hash, `git log main -- <caminho>` em cada caminho, pares supersedes/superseded by e amends/amended by, setas do Mermaid iguais aos metadados) e o `plantuml.jar` oficial (v1.2026.10) com `-checkonly`. |
| **Subagente revisor** (Claude Code, contexto limpo) | Revisão independente da entrega no papel do avaliador: leu o enunciado, refez as checagens, conferiu cada citação contra as fontes e apontou buracos no próprio script de verificação. Só leitura; as correções foram aplicadas depois, conferidas uma a uma. |

## Como o trabalho foi organizado

1. **Fork e clone completo.** Fork público e clone sem `--depth`; o histórico (161 commits de abril de 2019 a novembro de 2025, mais o export dos rastros e o enunciado em 2026) é material de trabalho.
2. **Rastros primeiro.** `contexto/LEIA-ME.md` (avisa que o material é incompleto e "As pessoas falam de memória"), depois `docs/ARQUITETURA.md`, o postmortem, as duas atas, o e-mail da DPO e os dois canais do Slack. Daqui saiu uma primeira lista de decisões com o porquê, quando existia.
3. **Histórico do git.** `git log --reverse --shortstat` inteiro, para achar decisões que os rastros não citam (Sentry, anexos em disco, Postgres) e para datar cada uma. Para cada candidato, `git show --stat` e o diff do commit que a implementa.
4. **Código do HEAD.** Rotas, kernels, middleware, tenancy, lembretes, anexos, models, configs, Dockerfile, nginx e compose, para saber o que ainda vale e o que foi desfeito.
5. **Triagem pelos 3 Es.** Cada candidato virou ADR ou entrou na lista de descartados com o critério que falhou. Saíram 16 ADRs e 11 descartes.
6. **ADRs**, em ordem cronológica, com evidências no fim de cada uma; em seguida o índice com o grafo.
7. **Verificação das ADRs** com o script (repetida depois de cada ajuste) até passar sem erro.
8. **HLD**, escrito a partir do código do HEAD, linkando as ADRs vigentes; os riscos vieram de ler o código com as decisões em mente.
9. **C4**: C1, C2 e C3 derivados do HLD; `-checkonly` rodado e os PNG gerados localmente para olhar o layout.
10. **Revisão independente** por um subagente com contexto limpo (prompt 5 abaixo); cada achado foi conferido na fonte antes de corrigir, e o verificador foi endurecido com os buracos que ele apontou.
11. **Este README.**

## Prompts usados

Os prompts abaixo foram usados no Claude Code ao longo da sessão. Os dois primeiros são adaptações dos agentes `adr-analyzer` e `adr-generator` do plugin do curso.

**1. Identificação das decisões (adaptado do `adr-analyzer`)**

```text
Você tem acesso ao repositório completo da Horalis (git log de 2019 a 2025, código no HEAD)
e aos rastros em contexto/, docs/ARQUITETURA.md e docs/postmortems/.
Monte uma lista de decisões arquiteturais candidatas. Para cada uma, traga:
- data mais antiga em que aparece (commit ou rastro) e o último commit que a implementa;
- hashes e arquivos que provam que ela existiu;
- o porquê e as alternativas, citando o arquivo e a linha do rastro de onde saíram;
- se ainda vale no HEAD ou quem a substituiu.
Regras: não preencha o porquê com o que parece razoável. Se nenhuma fonte diz por quê,
escreva "sem fonte". Classifique cada candidato pela regra dos 3 Es (estrutural, evidente,
estável) e diga qual critério falha nos que não viram ADR. Provas de conceito revertidas,
formatador, upgrade de versão, hotfix e ajuste de configuração não viram ADR.
```

**2. Geração de cada ADR (adaptado do `adr-generator`)**

```text
Escreva a ADR-NNN em MADR, em português, só com o que está nas evidências abaixo.
Metadados: Status (Proposed, Accepted, Rejected, Deprecated ou Superseded, em inglês),
Data AAAA-MM-DD igual à data de um commit ou rastro citado na própria ADR, Decisores e
Relações (supersedes, superseded by, amends, amended by, depends on, relates to, com link).
Seções: Contexto, Opções consideradas, Decisão, Consequências (Positivas e Negativas), Evidências.
Onde o porquê, as alternativas ou os decisores não estiverem nas fontes, escreva
"**Needs Input:**" dizendo o que falta saber e a quem perguntar. Nunca estime data.
Se duas fontes discordarem sobre o motivo, registre as duas, diga qual adotou e por quê.
Cite só hashes e caminhos que eu possa conferir com git cat-file -e e git log main -- <caminho>.
Não opine sobre a decisão: riscos vão para o HLD.
```

**3. Pergunta de checagem, repetida a cada afirmação de porquê**

```text
De onde saiu essa frase? Cite o arquivo e a data/linha do rastro ou o hash do commit.
Se for inferência sua, troque por Needs Input.
```

**4. Retrato do HEAD para HLD e C4 (no lugar do FDD que o gerador de C4 espera)**

```text
Descreva só o que existe no HEAD: containers do docker-compose.yml, rotas de routes/web.php
e routes/api.php, middleware, comandos agendados, jobs, canais de lembrete e integrações
externas encontradas no código. Para cada relação entre containers, diga o protocolo
(FastCGI, SQL, protocolo Redis, HTTPS). O que só aparece nos rastros (produção na AWS)
entra marcado como "segundo os rastros". Nada que foi removido do código pode aparecer como atual.
```

**5. Revisão independente (subagente, só leitura)**

```text
Você é um revisor rigoroso no papel do avaliador. NÃO altere arquivos nem faça commit.
Leia o enunciado (git show 683762f:README.md) e confira a entrega contra os critérios de aceite:
hashes, caminhos (inclusive fora de crases), datas na janela da decisão, relações nos dois
lados, Mermaid igual aos metadados, fidelidade de cada citação e porquê às fontes, cobertura,
casos que não são ADR, Needs Input e divergências, HLD e C4 contra o HEAD, README e restrições.
Procure também buracos no script de verificação. Relate por severidade, com arquivo, linha,
evidência (comando ou trecho da fonte) e correção. Não reporte suposição sem conferir.
```

## Erros da IA que peguei

1. **Canal de e-mail tratado como decisão sem porquê.** Ao ler o `git log`, a IA marcou `5b4aca3` ("remove canal de e-mail dos lembretes", 2023-12-05) como uma ADR com Needs Input, já que nenhum rastro explica a remoção. O diff de `ecca671` (2020-03-16) mostrou que o padrão do canal passou de `email` para `sms` em 2020, e o Slack de 2020-03-10 diz "um canal pra todo mundo, configurado no .env"; desde 2023-09 a cadeia é `['whatsapp', 'sms']`. O commit de 2023 só removeu código morto. **Correção:** saiu das ADRs, entrou nos descartados (falha em "evidente"), e a troca real de canal ficou registrada na [ADR-008](docs/adrs/ADR-008-lembretes-por-sms-via-twilio-com-interface-de-canal.md).
2. **Caminhos que não eram caminhos.** A primeira versão das ADRs citava entre crases storage/app/anexos, sentry/sentry-laravel, tymon/jwt-auth e adobe/s3mock. Parecem caminhos, mas os três últimos são nomes de pacote/imagem e a pasta de anexos nunca teve arquivo versionado. O verificador, rodando `git log main -- <caminho>`, devolveu os quatro como inexistentes; o avaliador reprovaria a ADR inteira. **Correção:** os quatro foram reescritos sem formato de caminho, e o script passou a ser rodado depois de cada edição.
3. **Data da migração para a AWS puxada de um commit que não prova a migração.** A IA propôs datar a [ADR-011](docs/adrs/ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md) em 2021-05-11, pelo commit `69b2887` ("configuração para rodar atrás do load balancer"). O diff só muda o `TrustProxies` e uma linha do `.env.example`; nada ali diz AWS. A única fonte que afirma a migração é a mensagem do Rafael em 2021-06-07 no `#arquitetura`. **Correção:** data 2021-06-07, com o commit citado só como implementação relacionada.
4. **Porquê plausível para o Postgres.** No rascunho da [ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md), a IA explicou a escolha do Postgres pelo recurso de schemas, usado no isolamento por clínica decidido na mesma reunião. Soa bem, mas a ata só diz "Banco: Postgres (o Rafael já deixou configurado)". **Correção:** a hipótese aparece como não adotada e o motivo ficou como Needs Input, com a pergunta a fazer.
5. **Ata tomada como retrato do código.** Ao descrever o worker no HLD, a IA repetiu a ata de 2022-05-20: "os jobs carregam o `tenant_id` no payload". O `app/Jobs/EnviarLembreteAgendamento.php` carrega só `agendamentoId` e não ativa a clínica. **Correção:** o HLD descreve o que o código faz e registra a diferença como risco (seção 10, itens 1 e 2).
6. **Regra do plugin que inventa data.** O `adr-generator` do curso instrui, como último recurso, a usar "Date Identified minus 1-2 years" quando não acha a data. Aqui isso violaria o critério de data. **Correção:** a regra foi trocada por "data igual à de um commit ou rastro citado; nunca estime".
7. **O que o revisor independente pegou na primeira versão.** O subagente revisor (prompt 5) encontrou erros que a primeira passada deixou passar, todos conferidos na fonte antes de corrigir:
   - citações alteradas: "quase sem mexer no job" na ADR-008, quando o Slack diz "quase não mexemos no job"; e uma frase do postmortem resumida entre aspas no HLD;
   - a janela de migração "terminou em 2022-06-27", mas 2022-06-27 é segunda-feira e a mensagem diz "janela de sábado concluída" (2022-06-25);
   - `4381c6b` descrito como o commit que "cria `routes/api.php`", mas `git log --diff-filter=A -- routes/api.php` aponta `c5c258b`; o prefixo v1 entra em `e75f608`;
   - um porquê sem fonte ("reaproveitando models e regras") para a API ficar no monólito, que virou Needs Input;
   - decisores inferidos (Helena e Beatriz na ADR-016, Helena na ADR-014) e um plano ("o resto na semana que vem se não aparecer problema") contado como fato;
   - riscos vistos por mim escritos como consequência das decisões (fail-open do escopo de tenant, tokens sem expiração, timeout da cadeia de canais), que pela restrição do desafio pertencem ao HLD;
   - uma relação do C2 (paciente → app) sem tecnologia, o que reprovaria o critério do C2;
   - a ADR-004 juntava canal (e-mail) e forma de execução (síncrona), mas a ADR-007 que a substitui só trocou a execução; foi renomeada para "Envio síncrono de lembretes por comando agendado".
   **Correção:** todos aplicados. Um achado do revisor não procedia (ele disse que o plugin do professor não estava no disco; está em `claude-mkt-place-main`, de onde a regra do item 6 foi lida).

## O que ficou em aberto (Needs Input)

Perguntas para quem viveu as decisões (Rafael Lima, Juliana Prado) ou para a Camila levar ao time:

- Por que PostgreSQL, e houve comparação com MySQL? ([ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md))
- Houve alternativa à execução síncrona dos lembretes em 2019? ([ADR-004](docs/adrs/ADR-004-envio-sincrono-de-lembretes-por-comando-agendado.md))
- Por que anexos no disco local em 2019, e houve outra opção considerada? ([ADR-005](docs/adrs/ADR-005-anexos-no-disco-local-do-servidor.md))
- O que motivou o Sentry? ([ADR-006](docs/adrs/ADR-006-sentry-para-rastreamento-de-erros.md))
- Por que a API ficou no monólito, e por que o GraphQL planejado em 2019 foi abandonado? ([ADR-009](docs/adrs/ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md))
- Por que sair da VPS para a AWS em 2021, e quem decidiu? ([ADR-011](docs/adrs/ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md))
- Outras opções avaliadas para anexos e sessão em 2021? ([ADR-012](docs/adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](docs/adrs/ADR-013-sessoes-no-redis.md))
- Quem mais participou das decisões de anexos em disco, Sentry e WhatsApp, além de quem aparece nas fontes? ([ADR-005](docs/adrs/ADR-005-anexos-no-disco-local-do-servidor.md), [ADR-006](docs/adrs/ADR-006-sentry-para-rastreamento-de-erros.md), [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md))

## Como conferir

```bash
# restrições
git merge-base --is-ancestor 683762ff17c93179b597bb06c703a80d82d82d06 main && echo ok
git diff --stat 683762ff17c93179b597bb06c703a80d82d82d06 main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'

# evidências de uma ADR
git cat-file -e 827b1b7 && git log main --oneline -- app/Tenancy/GerenciadorSchemas.php

# diagramas
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```
