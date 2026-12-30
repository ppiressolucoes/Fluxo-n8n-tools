# Ramificação piloto — importação de grupos

## Workflow

[WA - Importar Grupos Evolution - Piloto](../workflow/WA%20-%20Importar%20Grupos%20Evolution%20-%20Piloto.json)

O workflow é separado do fluxo ativo `WA Ads Diario 2X - Grupo Vendas (Cross)`, permanece inativo e usa as credenciais existentes `Evo N8N` e `PEL N8N Automações`.

## Fonte

O node nativo `Buscar grupos (atendimento)` consulta `groups-api / fetch-groups` na instância `atendimento`. O JSON pinado do workflow de propaganda contém 76 grupos, todos com `id` e `subject`, e não há IDs duplicados nesse conjunto.

## Mapeamento

| Evolution API | `WA_grupos_divulgacao` | Regra |
|---|---|---|
| `id` | `id_destino` | chave de correspondência |
| `subject` | `dsc_nome` | atualiza nome |
| instância fixa | `ind_instancia` | `atendimento` |
| — | `tpo_cliente` | `PENDENTE` somente na inserção |
| — | `ind_ativo` | `0` somente na inserção |
| — | `status_envio` | `0` somente na inserção |
| — | `dth_situacao` | `NOW()` |
| — | `link_acesso` | não preenchido automaticamente |

Quando o `id_destino` já existe, o SQL atualiza somente `dsc_nome`, `ind_instancia` e `dth_situacao`. Assim, classificação, ativação, status de envio e link administrados manualmente não são sobrescritos.

O SQL usa parâmetros do node MySQL; os campos textuais são codificados em base64 antes da consulta para evitar que vírgulas em nomes de grupos sejam interpretadas como separadores de parâmetros.

## Validações e limites

- `id_destino` precisa ser chave primária ou índice UNIQUE para o `ON DUPLICATE KEY UPDATE` funcionar como upsert.
- O fluxo não envia mensagens, não altera `WA_anuncio_divulgacao`, não ativa grupos e não chama logout/restart.
- `isCommunity` e o tamanho do grupo são preservados apenas na normalização para auditoria; a tabela atual não possui colunas específicas para esses dados.
- O piloto lê somente `atendimento`. Depois da validação, a mesma estrutura pode ser parametrizada para `pessoal` e `comercial`.

## Plano de execução

1. Importar o JSON como novo workflow inativo.
2. Executar `Buscar grupos (atendimento)` e confirmar a quantidade recebida.
3. Executar `Normalizar Grupos` e conferir `id_destino`, `dsc_nome` e `ind_instancia`.
4. Confirmar a chave/índice de `WA_grupos_divulgacao` antes do primeiro `Upsert`.
5. Executar o workflow completo e revisar `Resumo Importação`.
6. Consultar os registros inseridos/atualizados antes de qualquer ativação manual para disparos.
