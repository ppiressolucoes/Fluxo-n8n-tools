# Evoluções

## 2026-12-29 — V1 diagnóstico

- Analisado o workflow exportado `Easypanel + Evolution - Gestão de Instâncias.json`.
- Identificado uso periódico de `DELETE /instance/logout/{instance}` e ausência de consulta/validação de estado.
- Identificada chave de API em texto claro no node `INFO`; a versão registrada foi redigida.
- Documentada hipótese forte para o HTTP 500 no logout em instalações `v2.3.7`, condicionada à confirmação dos logs e da versão efetiva.
- Proposta arquitetura V2 sem logout periódico, com restart controlado, polling, isolamento de falhas e resumo estruturado.
- Nenhuma chamada operacional foi executada contra a Evolution API.
