# decision/policy — Regras de segurança e limites

## Objetivo
Definir e versionar as políticas que limitam a autoridade da IA, consumidas pelo despacho AGU.

## Conteúdo esperado
1. Limites de autoridade por classe de cenário (valores oriundos de HARA — nenhum valor declarado sem HARA).
2. Condições de bloqueio (dado vencido, confiança baixa, GNSS inconsistente, deadline excedido).
3. Especificação de SAFE_STATE e do mínimo estado de risco.
4. Rótulo `origin_label` obrigatório em toda evidência.

## Integração
- Políticas assinadas e versionadas por hash; hash registrado na auditoria WORM.
- Ver `whitelabel/AGU/policies/vehicle-control-v0.yaml` (rascunho) e `docs/integracao-agu.md`.

## Status
**RASCUNHO/NÃO VALIDADO.**
