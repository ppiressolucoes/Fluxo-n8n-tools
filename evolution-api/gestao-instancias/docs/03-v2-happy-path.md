# V2 — teste feliz, primeira iteração

Workflow: `Easypanel + Evolution - Gestão de Instâncias V2 - Happy Path.json`

Esta cópia evolui o fluxo original node a node e permanece inativa após a importação. Ela não executa logout.

## Sequência implementada

1. `Cron (Diário às 4h)` mantém o agendamento diário.
2. `INFO` mantém a lista inicial e a URL, remove a chave em texto claro e acrescenta parâmetros operacionais.
3. `Listar Instâncias` faz uma consulta somente leitura a `GET /instance/fetchInstances`.
4. `Preparar Instâncias` usa a allowlist configurada e mantém o fluxo resiliente se a descoberta falhar.
5. `Processar Cada Instância` e `Loop` continuam processando uma instância por vez.
6. `Consultar Estado Inicial` chama `GET /instance/connectionState/{instance}`.
7. `Avaliar Necessidade de Manutenção` evita restart quando a instância está `open`.
8. `2. Forçar Reconexão` chama `POST /instance/restart/{instance}` somente quando o estado está em `close` ou `forcar_restart` está habilitado.
9. `Delay Sincronização` aguarda 10 segundos.
10. `Validar Estado Final` consulta novamente o estado.
11. Os nodes de registro produzem um resultado por instância.
12. `Resumo da Execução` consolida sucessos, pendências e falhas.

Os HTTP Request usam a credencial existente `EvolutionApi Flow`, timeout de 15 segundos e resposta completa sem interromper o fluxo por status HTTP. A chave deve existir somente na credencial n8n.

## Primeiro teste seguro

1. Importe o JSON em uma cópia do workflow.
2. Confirme que a credencial `EvolutionApi Flow` aponta para o ambiente correto.
3. Mantenha `forcar_restart: false` no node `INFO`.
4. Execute manualmente e confira o resumo; para instâncias `open`, o resultado esperado é `health_check`/`sucesso` sem restart.
5. Para testar o caminho de restart, altere temporariamente `instancias` para uma única instância autorizada e `forcar_restart` para `true`, execute durante uma janela controlada e confirme `estado_final: open`.
6. Depois do teste, retorne `forcar_restart` para `false` antes de ativar o agendamento.

Esta iteração cobre o caminho feliz e o isolamento básico de erros. Tentativas adicionais com backoff serão acrescentadas após a validação do primeiro ciclo em uma única instância.
