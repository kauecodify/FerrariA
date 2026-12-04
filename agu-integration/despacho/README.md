# agu-integration/despacho — Cliente de despacho AGU

## Objetivo
Implementar o cliente de despacho local que submete toda proposta de atuação à camada AGU e aplica a resposta.

## Contrato
- `whitelabel/AGU/contracts/dispatch-v0.json` (rascunho v0, NÃO VALIDADO) e `docs/integracao-agu.md`.

## Regras de implementação (invioláveis)
1. `decision != APPROVE` ou resposta acima de `deadline_ms` → SAFE_STATE.
2. `sovereignBaseline: false` ou `rbac: denied` → SAFE_STATE.
3. Política com hash desconhecido → requisição recusada pelo veículo.
4. Falha total do AGU → SAFE_STATE (fail-closed, nunca fail-open).
5. Toda resposta gera `audit_id` gravado na trilha WORM.

## Execução local
- A checagem de despacho roda localmente no veículo (sem rede); alvo de latência < 2 ms a medir.
- Timeout implementado com relógio monotônico.

## Status
**NÃO IMPLEMENTADO.** Bloqueado até a auditoria do repositório AGU original e a aprovação dos testes de contrato.
