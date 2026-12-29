# Arquitetura V2 — proposta para aprovação

## Fluxo

Agendamento (`America/Sao_Paulo`) → carregar configuração segura → validar/listar instâncias → processar sequencialmente → consultar `connectionState` → decidir se há manutenção → `POST /instance/restart/{instance}` somente quando necessário → aguardar estabilização → consultar estado novamente → registrar resultado → resumo da execução.

## Regras operacionais

- Não executar `DELETE /instance/logout/{instance}` como manutenção periódica.
- Preservar a autenticação e os volumes existentes.
- Tratar 500, 502, 503, timeout e respostas inesperadas por instância.
- Continuar para a próxima instância após falha individual.
- Limitar tentativas e usar backoff; não permitir loop infinito.
- Registrar estado anterior, ação, estado final, tentativas, HTTP e mensagem.
- Usar a credencial n8n para `apikey`; nenhum segredo no JSON.
- Impedir execuções simultâneas do workflow.

## Decisões que precisam ser aprovadas

1. A versão/tag efetivamente instalada no EasyPanel.
2. Se instância em `close` deve receber restart automático ou somente alerta.
3. Limite de tentativas, backoff e janela de estabilização.
4. Frequência de execução e janela operacional.

O JSON completo da V2 será gerado somente após essas decisões.
