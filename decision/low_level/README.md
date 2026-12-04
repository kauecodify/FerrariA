# decision/low_level — Loop crítico local

## Objetivo
Implementar o loop de decisão de baixo nível que **nunca depende** de rede, satélite ou órbita: frenagem de emergência, desvio de obstáculo e parada semafórica.

## Requisitos
1. Execução local no SoC embarcado, com classe de tráfego C0 (prazo alvo ≤ 10 ms — a medir).
2. Deadline scheduling com watchdog por tarefa; ausência de heartbeat → SAFE_STATE.
3. Saída sempre passa pelo verificador determinístico e pelo despacho AGU local (fail-closed).
4. Resultado tardio de qualquer componente externo é descartado, nunca aplicado.

## Status
**NÃO IMPLEMENTADO.** Requisitos de ASIL a definir em HARA (`docs/seguranca-sotif.md`).
