# Resultado do upgrade para v2.3.8

Data: 2026-12-30

## Evidências observadas

- EasyPanel/Evolution Manager exibe `Version: 2.3.8`.
- Instâncias `pessoal`, `comercial` e `atendimento` aparecem como `Connected`.
- Logs da instância `atendimento` exibem `[Evolution API] [atendimento] v2.3.8`.
- Grupos permaneceram operantes após o deploy.

## Próxima configuração

- Cron mensal: `0 4 1 * *`.
- Timezone: `America/Sao_Paulo`.
- Instâncias: `atendimento`, `pessoal`, `comercial`.
- `forcar_restart`: `true` para a rotina mensal.
- Executar manualmente uma vez com as três instâncias antes de ativar o agendamento.
