# Teste de restart em sessão autenticada

Data: 2026-12-30

## Resultado

- Instância: `pessoal`
- Estado anterior: `open`
- Ação: `restart`
- Endpoint: `POST /instance/restart/pessoal`
- HTTP: `200`
- Estado final: `open`
- Resultado: `sucesso`
- Tentativas: `1`
- Mensagem: `Conexão restabelecida`

## Resumo n8n

```json
{
  "total": 1,
  "sucessos": 1,
  "pendentes": 0,
  "falhas": 0
}
```

## Conclusão

O fluxo consegue reinicializar uma sessão autenticada e validar o retorno para `open` sem logout e sem QR Code. O comportamento é diferente da instância `atendimento`, que estava `close` e permaneceu `connecting`, indicando necessidade de pareamento ou investigação de sessão.

A política diária ainda precisa ser definida: reiniciar sempre as instâncias `open` (`forcar_restart=true`) ou somente atuar em estados problemáticos. O workflow permanece inativo até essa decisão.
