# validation/metricas — Registro de métricas rotuladas

## Objetivo
Registrar toda métrica do projeto com rótulo de origem e evidência anexada. Este diretório é a fonte de verdade para promoções de status.

## Esquema de registro

```yaml
metric: <nome>
origin_label: SIMULACAO | BANCADA | PISTA | CAMPO
date: <ISO 8601>
setup: <hardware, software, versões, seeds>
results:
  p50_ms: null   # preencher com medição real
  p95_ms: null
  p99_ms: null
  deadline_miss_ratio: null
evidence: <arquivo/anexo com dados brutos>
reviewed_by: <PR de revisão>
```

## Regras
1. Nenhuma métrica é pública sem rótulo de origem.
2. Promoção de status (`NÃO VALIDADO` → `BANCADA` → `PISTA` → `CAMPO`) exige registro aqui + revisão em PR.
3. Divergência > 20% da meta do orçamento de latência aciona revisão de `docs/orcamento-latencia.md`.
4. Números sem fonte verificável são proibidos — usar "a medir".

## Status
**VAZIO.** Nenhuma medição registrada ainda.
