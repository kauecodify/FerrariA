# infra/ci-cd — Pipeline de integração e entrega contínua

## Escopo
1. **CI**: lint, testes de contrato AGU (bloqueantes no caminho de atuação), validação de esquemas de política/contrato, verificação de rotulagem (`NÃO VALIDADO` obrigatório onde não há evidência).
2. **Versionamento de modelos**: modelos assinados, hash registrado, rollout canário por frota/tenant, rollback automático em regressão de métricas de segurança.
3. **Feature flags**: funcionalidades novas entram desabilitadas; habilitação por evidência.
4. **Testes de latência**: suíte de bancada com medição por etapa e comparação ao orçamento (`docs/orcamento-latencia.md`); regressão de latência bloqueia merge.
5. **Telemetria**: pipeline de métricas rotuladas para `validation/metricas/`.

## Regras
- Nenhum deploy toca a camada AGU sem testes de contrato aprovados.
- Nenhum artifact não assinado é deployado (ver `infra/ota/`).

## Status
**NÃO IMPLEMENTADO.**
