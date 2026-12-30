# Resultado — importação de grupo novo

Data: 2026-12-30

## Resultado da execução

- Workflow: `WA - Importar Grupos Evolution - Piloto`
- Instância de origem: `atendimento`
- Grupos novos após deduplicação global: `1`
- Comunidades/subgrupos excluídos: sim
- Inserção MySQL: sucesso

## Registro criado

- `id`: `200`
- `dsc_nome`: `Divulga Entorno do Df Val/ocidental/Jardim ingá/ Luziânia`
- `id_destino`: `120363182188932500@g.us`
- `tpo_cliente`: `PENDENTE`
- `ind_instancia`: `atendimento`
- `ind_ativo`: `0`
- `status_envio`: `0`
- `link_acesso`: `NULL` — a Evolution respondeu `not-authorized` ao buscar o convite.

## Impacto no fluxo de propaganda

Nenhum disparo foi habilitado. O fluxo `WA Ads Diario 2X - Grupo Vendas (Cross)` busca somente `tpo_cliente='VENDAS'`, `ind_ativo=1` e `status_envio=0`; o novo registro não atende a esses critérios.

A deduplicação agora é global por `id_destino`, sem filtrar por instância. Comunidades e subgrupos vinculados são excluídos por `isCommunity`, `isCommunityAnnounce` e `linkedParent`.
