# Gestão e Sincronização de Instâncias — Evolution API

Projeto dedicado à manutenção controlada das instâncias Evolution API pelo n8n.

## Estado atual

- Diagnóstico do workflow original concluído.
- Workflow original preservado fora do repositório; a cópia versionada é redigida e não contém a chave de API.
- Arquitetura V2 proposta, ainda aguardando confirmação da versão instalada e aprovação antes da geração do JSON definitivo.
- Não foi executado logout, restart, alteração de sessão, PostgreSQL, Redis ou EasyPanel.

## Artefatos

- [Diagnóstico V1](docs/01-diagnostico-v1.md)
- [V2 — teste feliz](workflow/Easypanel%20%2B%20Evolution%20-%20Gest%C3%A3o%20de%20Inst%C3%A2ncias%20V2%20-%20Happy%20Path.json)
- [V2 — instruções de teste feliz](docs/03-v2-happy-path.md)
- [Workflow original redigido](workflow/Easypanel%20%2B%20Evolution%20-%20Gest%C3%A3o%20de%20Inst%C3%A2ncias.redacted.json)
- [Hash SHA-256 do original local](workflow/ORIGINAL-SHA256.txt)

A chave global deve permanecer em uma credencial n8n do tipo Header Auth (`apikey`). Nunca adicione chaves ou tokens ao JSON versionado.
