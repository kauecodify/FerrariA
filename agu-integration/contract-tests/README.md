# agu-integration/contract-tests — Testes de contrato com AGU

## Objetivo
Garantir, por teste automatizado, que a integração com a camada AGU respeita os invariantes de segurança. **Obrigatórios para qualquer alteração no caminho de atuação.**

## Casos mínimos
1. **Aprovação dentro do prazo**: despacho válido com política conhecida → `APPROVE` dentro de `deadline_ms` (bancada).
2. **RBAC negativo**: sem `sovereignBaseline` ou com papel não autorizado → sempre `REJECT`; nenhum comando emitido.
3. **Timeout**: AGU não responde em `deadline_ms` → SAFE_STATE, sem comando pendente aplicado.
4. **Resposta inválida**: payload malformado, hash desconhecido → SAFE_STATE.
5. **Auditoria**: cada despacho (aprovado ou não) gera `audit_id` verificável na trilha WORM.
6. **Falha de processo AGU**: crash/restart → SAFE_STATE; recuperação não reaplica comandos antigos.

## Regras
- Testes rodam contra instância de referência do AGU após auditoria.
- Resultado tardio é falha, não passagem com atraso (semântica de deadline, não de throughput).
- PR sem estes testes no caminho de atuação é bloqueado.

## Status
**NÃO IMPLEMENTADO.** Contrato v0 é rascunho até auditoria do AGU.
