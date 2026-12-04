# perception/semaforo — Estado de semáforo (SPaT + fallback visual)

## Objetivo
Determinar o estado do semáforo por duas vias independentes:
1. **V2X**: mensagem SPaT/MAP (SAE CTI 4501; ISO/CD TS 19091) via C-V2X PC5/Uu — classe C1, prazo alvo ≤ 50 ms.
2. **Fallback visual**: percepção embarcada do cabeço semafórico por câmera, quando SPaT ausente/vencido.

## Regras de fusão
- SPaT válido (idade < prazo da classe) tem precedência sobre o visual.
- SPaT vencido ou inconsistente com o visual → usa visual com margem de segurança ampliada e registra discrepância.
- Ambos indisponíveis → comportamento conservador (tratar como interseção não controlada com margem máxima) e registro do evento.

## Predição de estado
- Predição de tempo restante de fase usa apenas SPaT com *countdown* confiável; sem SPaT, não há predição — somente observação.

## Status
**NÃO IMPLEMENTADO.** Testes dependem de RSU/interseção conectada ou RSU própria em pista fechada (ver R3 em `docs/validacao-cenario-real.md`).
