# connectivity/ntn — Enlace satelital 5G NTN

## Objetivo
Enlace satelital complementar (3GPP NTN NR, Release 17/18) para dados situacionais e cache preditivo — **nunca** para o loop crítico.

## Restrições físicas consideradas
- Propagação LEO: faixa típica 20–40 ms (referência de literatura; a medir no testbed).
- Handover/re-sincronização: 50–150 ms (referência; a medir).
- Doppler, obstrução urbana, visada intermitente: tratados como indisponibilidade temporária.
- GNSS degradado: cross-check com odometria e mapa; solução inconsistente é rejeitada.

## Requisitos
1. Classes C4/C5 somente; tarefa com prazo < 100 ms nunca é roteada ao enlace.
2. *Deadline miss* no enlace → cancelamento e operação com último estado válido/local.
3. Estatísticas de latência, perda e visada registradas com rótulo de origem.

## Status
**EXPERIMENTAL / NÃO VALIDADO.** Depende de disponibilidade comercial de NTN veicular e de campanha de medição (FASE 3).
