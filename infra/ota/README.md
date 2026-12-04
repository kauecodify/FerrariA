# infra/ota — Atualização OTA assinada e rollback

## Objetivo
Atualização segura de software e modelos no veículo, com conformidade de referência UNECE R156 (SUMS) — certificação não presumida.

## Requisitos
1. **Assinatura**: todos os artifacts assinados (cadeia de confiança de chave a chave); verificação de integridade no boot.
2. **Staging**: rollout por frota/tenant com *canary* e monitoramento de métricas de segurança.
3. **Rollback**: versão anterior permanece assinada e pronta; regressão de métricas dispara rollback automático; rollback reexecuta testes de contrato antes do retorno ao serviço.
4. **Validação prévia**: nenhuma atualização sem validação em gêmeo digital e no orçamento de latência.
5. **Auditoria**: cada atualização e rollback gera evento WORM (hash anterior → novo hash).

## Status
**NÃO IMPLEMENTADO.**
