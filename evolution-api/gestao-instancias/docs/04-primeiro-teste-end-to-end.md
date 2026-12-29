# Primeiro teste end-to-end — resultado

Data: 2026-12-29

## Execução

- Instância testada: `atendimento`
- Instâncias configuradas: `[`atendimento`]`
- `forcar_restart`: `false`
- Estado inicial: `close`
- Ação escolhida: `connect`
- Estado final após estabilização: `connecting`
- HTTP: `200`
- Resultado: `pendente`

## Resumo retornado pelo workflow

```json
{
  "total": 1,
  "sucessos": 0,
  "pendentes": 1,
  "falhas": 0
}
```

## Interpretação

A API aceitou a solicitação de conexão, mas a sessão não chegou a `open` durante a janela de 10 segundos. Este teste confirma o processamento sequencial, a validação pós-conexão, o isolamento do resultado e o resumo final. Ele não comprova recuperação automática da sessão autenticada.

A instância já estava `close` antes do teste. O próximo passo é observar se ela evolui para `open` sem nova ação e, em paralelo, validar o corpo/logs da chamada `connect`. Não executar logout, delete ou novas tentativas repetidas enquanto o estado estiver `connecting`.
