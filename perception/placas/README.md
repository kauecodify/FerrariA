# perception/placas — Detecção e classificação de placas regulamentadoras

## Objetivo
Detecção e classificação de placas regulamentadoras brasileiras (classe R-*) para o pipeline de percepção embarcada (classe de tráfego C2, prazo alvo ≤ 20 ms — a medir).

## Dataset de referência
- **BR-RTSD40k** — 41.016 imagens anotadas de placas R-*. Verificar licença e distribuição de classes antes de uso comercial (ver `docs/limitacoes-dependencias.md`).

## Escopo do módulo
1. Treino/ajuste fino com BR-RTSD40k + aumento com dados de pista rotulados (nunca misturar sem rótulo de proporção).
2. Quantização INT8 e otimização para runtime de inferência embarcada.
3. Calibração de confiança e limiar por classe de SOTIF.
4. Benchmark com rótulo de origem obrigatório: `SIMULAÇÃO`, `BANCADA`, `PISTA`.

## Status
**NÃO IMPLEMENTADO.** Nenhuma métrica de precisão pode ser afirmada antes de medição registrada em `validation/metricas/`.
