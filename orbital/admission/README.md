# orbital/admission — Política de admissão orbital

## Objetivo
Definir quais tarefas podem ser roteadas ao processamento orbital. A latência orbital é **inadequada para controle de frenagem e desvio de obstáculo** — a política existe para garantir isso por construção.

## Política
| Prazo da tarefa | Roteamento |
|---|---|
| < 100 ms | sempre local (C0–C3) |
| 100 ms – 1 s | edge terrestre quando disponível; senão local |
| ≥ 1 s | admissível para órbita (C5) |

## Tarefas admissíveis (referência)
- Reconciliação de mapas HD.
- Inferência em lote de detecção de obstáculos (contexto de rota, não tempo real).
- Correções GNSS/RTK (via serviço PPP-RTK; disponibilidade regional).
- Cache preditivo de SPaT/limites de rota.

## Garantias
1. Nenhuma tarefa C0–C3 pode ser roteada ao orbital — verificação em tempo de despacho.
2. Resultado orbital que chega após o prazo é descartado, nunca aplicado.
3. Toda execução orbital é registrada (latência medida, visada, rótulo `BANCADA` até validação em voo).

## Status
**ESPECIFICADO / NÃO IMPLEMENTADO.** Latência orbital real é **NÃO VALIDADO**; depende de hardware e constelação reais (ver `docs/limitacoes-dependencias.md`).
