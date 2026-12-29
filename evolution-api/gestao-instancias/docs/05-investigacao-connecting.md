# Investigação — estado `connecting` e finalização do restart

Data: 2026-12-29

## Conclusão

O n8n consegue finalizar automaticamente o ciclo somente quando a sessão autenticada continua válida:

```text
POST /instance/restart/{instance}
  → aguardar
  → GET /instance/connectionState/{instance}
  → open = sucesso
```

Quando a instância está `close`, `GET /instance/connect/{instance}` inicia o processo de pareamento. Se a resposta contém `code`, `base64` ou `pairingCode`, a API está aguardando uma ação no WhatsApp. O n8n pode registrar e alertar, mas não consegue concluir QR Code/pairing sem ação humana.

## Evidência do teste

A instância `atendimento` retornou:

```json
{
  "state": "connecting"
}
```

O primeiro teste end-to-end registrou `pendente` após 10 segundos. A resposta de conexão continha um `code`, portanto não foi comprovada uma reconexão automática com as credenciais existentes.

## Compatibilidade v2.3.7

Há um relato específico da v2.3.7 em que o pairing code é gerado, o WhatsApp não conclui o vínculo e a instância permanece `connecting`: https://github.com/evolution-foundation/evolution-api/issues/2696

Há também relatos de instâncias que aparecem `open` enquanto o socket não recebe mensagens, situação em que restart direcionado pode recuperar sessões ainda autenticadas, mas não substitui um pareamento quando as credenciais foram invalidadas: https://github.com/evolution-foundation/evolution-api/issues/2778

## Estratégia n8n revisada

1. `open` + manutenção autorizada: chamar `POST /instance/restart/{instance}`.
2. Aguardar e fazer polling de `connectionState` com limite, por exemplo 6 tentativas de 5 segundos.
3. `open`: registrar `sucesso`.
4. `connecting` sem QR/pairing: continuar polling até o limite e registrar `timeout_connecting`.
5. `connecting` com `code`, `base64` ou `pairingCode`: registrar `auth_required` e parar novas tentativas.
6. `close`: chamar `GET /instance/connect/{instance}` uma única vez; se houver QR/pairing, registrar `auth_required`.
7. Nunca usar `DELETE /instance/logout/{instance}` como manutenção.

## Próxima validação

- Não repetir `connect` para `atendimento` enquanto permanecer `connecting`.
- Consultar logs da Evolution no horário do teste, filtrando `atendimento`, `qrcode.updated`, `connection.update`, `401`, `408`, `515`, `device_removed` e `companion_reg_refresh`.
- Testar o ramo `POST /instance/restart` somente com uma instância que esteja comprovadamente `open`.
- Não alterar PostgreSQL, Redis, volumes ou imagem antes da coleta desses logs.
