# ADR-014: Criptografia por campo de CPF e notas clínicas, com hash com chave para busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, após consulta de Rafael e Helena Duarte à DPO Paula Mendes
- **Relações:** nenhuma.

## Contexto

Depois do incidente de 2022-04-12, o time começou a avaliar deixar de separar cada clínica num schema próprio. Rafael e Helena consultaram a DPO. Em 2022-05-03 ela respondeu que unificar não é proibido pela LGPD, mas tira a proteção que vinha "de graça" da separação; e que a criptografia de disco do banco gerenciado "não basta", porque não protege contra acesso pela aplicação nem contra uma consulta mal escrita que traga registros de outra clínica.

## Opções consideradas

1. **Confiar só na criptografia em repouso do RDS.** Rejeitada pela DPO (item 2 do e-mail).
2. **Criptografia por campo de `cpf` e `notas_clinicas`, feita pela aplicação, com um hash com chave do CPF para a busca** (itens 1 e 3 do e-mail).
3. **Unificar primeiro e "criptografar depois".** Não recomendado pela DPO (item 4).

## Decisão

Opção 2, aceita por Rafael em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu."

- `cpf` (paciente) e `notas_clinicas` (agendamento) com o cast `encrypted` do Laravel (chave da aplicação);
- coluna `cpf_hash` com HMAC-SHA256 e chave própria (`CPF_HASH_KEY`), separada do banco, usada na busca por CPF;
- comando `pacientes:criptografar` para converter os dados já gravados.

Casts e `cpf_hash` entraram em produção em 2022-05-17, segundo a ata de 2022-05-20.

## Consequências

### Positivas

- Quem lê a tabela direto vê só texto cifrado; uma consulta que fuja do escopo de clínica não expõe CPF nem notas em claro.
- A busca por CPF continua funcionando pelo `cpf_hash`.
- Foi condição para a unificação dos schemas ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).

### Negativas

- O CPF cifrado "não pode ser pesquisado diretamente" (DPO); a busca passa a depender do `cpf_hash`, por igualdade exata.
- Duas chaves a guardar fora do banco: a de criptografia e a do hash do CPF ("A chave desse cálculo deve ficar separada do banco, como a chave de criptografia", DPO).
- A recomendação de atualizar o RIPD e de restringir o acesso direto ao banco não tem evidência de conclusão nas fontes.

## Evidências

- Commits: `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes).
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail da DPO de 2022-05-03 e resposta de Rafael de 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
