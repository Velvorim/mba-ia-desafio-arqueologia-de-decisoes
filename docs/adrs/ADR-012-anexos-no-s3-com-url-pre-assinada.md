# ADR-012: Anexos no Amazon S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (decisão); Thiago Fonseca e Juliana Prado (implementação)
- **Relações:**
  - supersedes [ADR-005](ADR-005-anexos-no-disco-local-do-servidor.md)
  - depends on [ADR-011](ADR-011-migracao-da-hospedagem-da-vps-para-a-aws.md)
  - relates to [ADR-013](ADR-013-sessoes-no-redis.md)

## Contexto

Em 2021-08-09 subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte, a Clínica Movimento reclamou que "o anexo sumiu": o upload caía numa instância e o download na outra, porque os anexos ficavam no disco local ([ADR-005](ADR-005-anexos-no-disco-local-do-servidor.md)). A segunda instância foi retirada até resolver.

## Opções consideradas

- Manter disco local com uma instância só (situação provisória do dia 2021-08-10).
- Armazenamento de objetos S3, na AWS onde a produção já estava (escolhido).
- **Needs Input:** as fontes não registram outras alternativas avaliadas (disco compartilhado entre instâncias, por exemplo). A decisão aparece já tomada na mensagem de Rafael.

## Decisão

"anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público". Bucket com bloqueio de acesso público e criptografia, e uma role da aplicação só com put/get nele. Os arquivos existentes foram copiados pelo comando `anexos:migrar-para-s3` (removido depois de executado, em `d7a7363`). No HEAD a URL vale 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`) e os arquivos ficam no bucket sob um prefixo por clínica e por agendamento, com nome UUID.

## Consequências

### Positivas

- Instâncias sem estado de arquivo: as duas voltaram ao balanceador em 2021-08-18, com upload e download testados alternando instância.
- O arquivo nunca fica público; o acesso é por URL temporária gerada depois do login.

### Negativas

- A troca exigiu copiar cerca de 41 mil arquivos e conferir as contagens antes de apagar o disco local (2021-08-18 e 2021-08-19).
- Em desenvolvimento é preciso um S3 local no compose (MinIO no início; S3Mock da Adobe no HEAD) e um endpoint público separado para as URLs (`AWS_PUBLIC_ENDPOINT`).

## Evidências

- Commits: `72295a3` (disco S3 e serviço S3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando para migrar anexos locais), `6ac7756` (content-type), `e1f518b` (testes com storage fake), `23ac85a` (bucket criado na subida do S3 local).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 09:12 a 2021-08-19 11:40).
