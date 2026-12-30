# Decisão de política operacional — manutenção mensal

Data: 2026-12-30

## Política aprovada

- Frequência: mensal.
- Escopo: todas as instâncias configuradas.
- Ação: reiniciar instâncias que estejam `open`, validar retorno para `open` e registrar o resultado.
- `logout` continua proibido na manutenção automática.
- `atendimento` precisa ser recuperada antes da ativação do ciclo mensal.

## Estado atual

- `pessoal`: testada com sucesso — `open → restart → open`.
- `atendimento`: permanece `connecting` após `connect`, com necessidade de QR Code/pairing ou investigação adicional da sessão.

## Próximos passos

1. Concluir o pareamento manual de `atendimento` ou diagnosticar a sessão sem apagar dados.
2. Confirmar `connectionState=open` para `atendimento`.
3. Configurar `INFO.instancias` com todas as instâncias.
4. Definir o dia do mês e horário do cron.
5. Alterar `forcar_restart` para `true` na rotina mensal.
6. Executar uma validação manual com as duas instâncias antes de ativar o agendamento.
