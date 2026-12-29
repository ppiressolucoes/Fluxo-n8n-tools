# Diagnóstico — Gestão e Sincronização de Instâncias Evolution API

Data da análise: 2026-12-29

## Escopo e evidências

Arquivo analisado: `Easypanel + Evolution - Gestão de Instâncias.json`.

O workflow exportado está inativo (`active: false`) e contém sete nodes:

- Schedule Trigger com cron `0 4 * * *`;
- Set `INFO`;
- Split Out `Processar Cada Instância`;
- Split in Batches `Loop`;
- HTTP Request `1. Desconectar Socket`;
- Wait de 10 segundos;
- HTTP Request `2. Forçar Reconexão`.

Não foram encontrados, neste workspace, arquivos de EasyPanel, Docker Compose, variáveis de ambiente ou outro artefato que confirme a imagem/versão instalada. A versão efetiva permanece **não confirmada**.

## Inconsistências e riscos identificados

1. **Chave de API exposta no JSON.** O node `INFO` contém `global_api_key` em texto claro. A chave também não é usada pelos dois HTTP Request, que referenciam a credencial n8n `EvolutionApi Flow`. Isso cria uma cópia desnecessária de segredo no export e pode exigir rotação da chave caso este arquivo tenha sido compartilhado.

2. **Logout usado como manutenção normal.** `DELETE /instance/logout/{instance}` encerra a sessão autenticada do WhatsApp e remove credenciais de autenticação/cache da sessão. Isso contraria o objetivo de preservar pareamento e evitar QR Code.

3. **Ausência de consulta de estado.** O fluxo não chama `GET /instance/connectionState/{instance}` nem `GET /instance/fetchInstances`. Portanto, reinicia instâncias saudáveis e não distingue `open`, `connecting`, `close` ou estado desconhecido.

4. **Sem tratamento de erros.** Os HTTP Request têm `options: {}` e não configuram timeout, retry, captura de status ou `continueOnFail`. Um 4xx/5xx interrompe o processamento e impede as demais instâncias.

5. **Sem validação pós-restart.** O fluxo aguarda 10 segundos e retorna ao loop. Não consulta novamente o estado, não limita tentativas e não registra o resultado definitivo.

6. **Sem resumo estruturado.** Não há coleta de estado anterior, ação, estado final, tentativas, latência ou mensagem de erro.

7. **Configuração de instâncias hardcoded.** `atendimento` e `pessoal` estão fixados no Set. Isso é aceitável como allowlist inicial, mas não há descoberta/validação contra a API nem um ponto de configuração documentado para expansão.

8. **Timezone não definido no workflow.** O cron é `0 4 * * *`, mas o JSON não define `America/Sao_Paulo`. O horário real depende do timezone configurado no n8n/contêiner.

9. **Nome de instância não é codificado na URL.** A interpolação direta funciona para os nomes atuais, mas nomes futuros contendo espaço ou caracteres reservados podem gerar URL inválida.

10. **Prevenção de execução simultânea ausente.** Não há lock ou limite por workflow. Uma execução manual ou atrasada pode coincidir com a agendada.

## Endpoints e versão

A implementação pública da Evolution API expõe, no controlador de instâncias, os endpoints:

- `GET /instance/fetchInstances`;
- `GET /instance/connectionState/{instance}`;
- `POST /instance/restart/{instance}`;
- `DELETE /instance/logout/{instance}`.

O código do roteador mostra os métodos HTTP e os caminhos desses endpoints. O `restart` é o candidato a manutenção porque atua sobre a instância existente; o `logout` é uma operação de encerramento de sessão.

A documentação/código público identifica a release `2.3.7` como uma versão da linha v2. Porém, não é seguro assumir que essa é a versão do EasyPanel. A confirmação deve vir do serviço instalado, por um destes meios:

- EasyPanel: abrir o serviço Evolution e consultar a imagem/tag efetivamente implantada;
- VPS: consultar a imagem do contêiner (por exemplo, `docker ps --format '{{.Image}}'`);
- API: consultar `GET /` e registrar o campo `version`, se o endpoint raiz estiver habilitado.

## Investigação do HTTP 500

Há um bug reportado para `evoapicloud/evolution-api:v2.3.7` em que:

- `DELETE /instance/logout/{instance}` fecha a sessão;
- o pós-processamento de eventos/mensagens falha em `messageUpdate.create` no Prisma;
- a API devolve HTTP 500 mesmo com a sessão já em estado `close`.

Sem o log do contêiner e o corpo exato da resposta da instância afetada, isso deve ser tratado como **hipótese forte**, não como causa confirmada. A confirmação exige correlacionar o horário da execução do n8n com os logs da Evolution API e do PostgreSQL.

Mesmo que o 500 seja causado por outro erro interno, o uso de logout periódico continua operacionalmente incorreto para o objetivo deste projeto.

## Arquitetura V2 proposta

1. **Agendamento**
   - Schedule configurado explicitamente para `America/Sao_Paulo`;
   - frequência configurável;
   - execução concorrente bloqueada/limitada a uma instância do workflow.

2. **Configuração segura**
   - URL em variável/configuração do workflow;
   - API key exclusivamente em credencial n8n do tipo Header Auth, cabeçalho `apikey`;
   - allowlist inicial de instâncias em configuração sem segredo;
   - nenhum segredo no JSON exportado.

3. **Descoberta e estado**
   - opcionalmente chamar `fetchInstances` para validar que as instâncias configuradas existem;
   - para cada instância, chamar `connectionState`;
   - registrar estado anterior e resposta bruta normalizada.

4. **Critério de manutenção**
   - `open`: não reiniciar por padrão; registrar `health_check`;
   - `connecting`: aguardar/polling limitado antes de agir;
   - `close` ou estado inválido: aplicar política controlada de reconexão/restart, sem logout;
   - nunca executar `logout` automaticamente.

5. **Restart controlado**
   - `POST /instance/restart/{instance}`;
   - timeout por requisição;
   - no máximo N tentativas por instância;
   - backoff entre tentativas;
   - intervalo entre instâncias.

6. **Validação pós-restart**
   - aguardar estabilização;
   - repetir `connectionState` até `open` ou até o limite;
   - classificar `sucesso`, `pendente` ou `falha`;
   - não iniciar loop infinito.

7. **Isolamento de falha**
   - cada instância passa por uma sub-rotina com captura de erro;
   - 500, 502, 503, timeout e resposta inesperada viram resultado daquela instância;
   - o loop continua para as demais.

8. **Resumo**
   - gerar array estruturado com `instancia`, `estado_anterior`, `acao`, `estado_final`, `resultado`, `tentativas`, `status_http`, `mensagem` e timestamps;
   - emitir um resumo final da execução.

9. **Investigação da mensagem “Aguardando mensagem...”**
   - separar o indicador de conexão (`connectionState`) da entrega/sincronização de mensagens;
   - correlacionar estado da instância, eventos/webhooks `messages.upsert`/sincronização, logs Baileys, Redis, PostgreSQL e versão da Evolution;
   - medir se o restart melhora o sintoma sem afirmar causalidade antes de uma janela de observação.

## Plano de validação antes do workflow definitivo

1. Confirmar a imagem/tag e a versão real instalada.
2. Obter o corpo completo do 500 e os logs da Evolution API no mesmo horário.
3. Testar somente leitura em uma instância: `fetchInstances` e `connectionState`.
4. Executar restart controlado em uma única instância de teste, sem logout.
5. Validar que a sessão permanece autenticada e que o estado volta a `open`.
6. Testar uma instância com falha e verificar que a segunda continua sendo processada.
7. Só depois importar/ativar a V2 em cópia do workflow.

## Referências consultadas

- Roteador de instâncias no código da Evolution API: https://github.com/evolution-foundation/evolution-api/blob/main/src/api/routes/instance.router.ts
- Controlador de instâncias no código da Evolution API: https://github.com/evolution-foundation/evolution-api/blob/main/src/api/controllers/instance.controller.ts
- Release/package `2.3.7`: https://github.com/evolution-foundation/evolution-api/releases
- Relato de HTTP 500 no logout em `v2.3.7`: https://github.com/evolution-foundation/evolution-api/issues/2567
- Relato de instância `open` sem receber mensagens e restart direcionado: https://github.com/evolution-foundation/evolution-api/issues/2778

## Decisões pendentes

- versão/tag efetivamente instalada;
- timezone efetivo do n8n;
- política aprovada para instâncias em `close` (restart imediato ou apenas alerta);
- limites de tentativas/backoff;
- autorização para gerar o JSON completo da V2 após a aprovação da arquitetura.
