# Avaliação de upgrade da Evolution API

Data: 2026-12-30

## Recomendação

Recomenda-se avaliar e, após snapshot/teste, atualizar da imagem `evoapicloud/evolution-api:v2.3.7` para `evoapicloud/evolution-api:v2.3.8`.

A `v2.3.8` corrige problemas de stanzas `<status>` do Baileys que podem deixar a instância `open` sem receber mensagens ou com mensagens atrasadas, além de manter a fila offline funcionando. Esses sintomas são compatíveis com o problema investigado nos grupos.

Não recomendamos saltar diretamente para `v2.4.0` nesta etapa: a release exige ativação de licença e traz mudanças operacionais adicionais.

## Procedimento recomendado

1. Manter as instâncias conectadas e registrar o estado atual.
2. Fazer snapshot/backup do serviço Evolution, volume de sessões, PostgreSQL e Redis.
3. Exportar as variáveis e a configuração atual do EasyPanel.
4. Alterar somente a imagem da Evolution para `evoapicloud/evolution-api:v2.3.8`.
5. Não apagar volumes, não recriar PostgreSQL/Redis e não alterar chaves.
6. Fazer redeploy do serviço Evolution em janela controlada.
7. Validar `connectionState` das três instâncias existentes (`pessoal`, `comercial`, `atendimento`).
8. Testar recebimento em grupo, envio, webhooks e execuções n8n.
9. Manter rollback para `v2.3.7` caso haja regressão.

## Referências

- Release oficial v2.3.8: https://github.com/evolution-foundation/evolution-api/releases
- Problema de mensagens interrompidas/atrasadas corrigido em v2.3.8: https://github.com/evolution-foundation/evolution-api/issues/2778
- Changelog oficial: https://github.com/evolution-foundation/evolution-api/blob/main/CHANGELOG.md

A atualização da imagem não foi executada. O workflow n8n permanece separado e inativo até a política mensal e a validação do ambiente.
