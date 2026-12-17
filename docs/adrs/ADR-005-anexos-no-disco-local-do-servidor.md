# ADR-005: Anexos guardados no disco local do servidor

- **Status:** Superseded
- **Data:** 2019-06-07
- **Decisores:** Juliana Prado (autora do commit); **Needs Input** sobre quem mais participou
- **Relações:**
  - superseded by [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

A recepção precisava anexar exames e documentos aos agendamentos. Em junho de 2019 a produção era uma única VPS com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor.

## Opções consideradas

- Disco local do servidor (disco `anexos` no `config/filesystems.php`, pasta de anexos dentro do storage da aplicação) (escolhido).
- **Needs Input:** as fontes não registram nenhuma alternativa avaliada (armazenamento de objetos, banco etc.) nem o motivo da escolha. Não há discussão no Slack nem em ata sobre anexos antes de 2021. Falta perguntar à Juliana Prado ou ao Rafael Lima se houve outra opção e por que o disco local.

## Decisão

Guardar os arquivos no disco local, separados por agendamento, com download passando pelo Laravel (`GET /anexos/{id}`), que confere o login antes de entregar o arquivo.

## Consequências

### Positivas

- Nenhum serviço adicional; funcionava sem configuração extra na VPS única.
- O download autenticado pela aplicação evitava expor os arquivos publicamente.

### Negativas

- Prendeu o estado à máquina: ao subir a segunda instância atrás do balanceador em 2021-08-09, uploads feitos numa instância davam 404 na outra ("o anexo sumiu"), e a segunda instância teve de ser retirada.
- Ocupava o disco da VPS, cujo espaço e backup eram geridos à mão.
- Substituída pelo S3 com URL pré-assinada ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)); os ~41 mil arquivos foram copiados e apagados do disco local em 2021-08-19.

## Evidências

- Commits: `33e9bfb` (upload de anexos no agendamento), `1eec607` (anexos no S3, que substitui esta decisão).
- Arquivos: `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `database/migrations/2019_06_07_110000_create_anexos_table.php`, `docs/ARQUITETURA.md` (seção "Anexos").
- Rastros: `docs/ARQUITETURA.md`; `contexto/slack/arquitetura.md` (2021-08-10 10:40 a 11:05).
