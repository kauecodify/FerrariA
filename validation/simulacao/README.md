# validation/simulacao — Gêmeo digital e simulação

## Objetivo
Validar percepção, decisão e orçamento de latência em ambiente controlado, com rótulo obrigatório `SIMULAÇÃO` em toda métrica.

## Componentes
1. **Pipeline de percepção em simulador** com BR-RTSD40k (placas R-*).
2. **Gêmeo digital de interseção semafórica** com SPaT/MAP sintético (SAE CTI 4501; ISO/CD TS 19091), estados e timestamps controlados.
3. **Modelo de canal NTN-V2X**: latência LEO, Doppler e handover com curvas publicadas (propagação 20–40 ms; re-sync 50–150 ms).
4. **Relatório de lacunas**: o que o simulador não captura (térmica orbital, radiação, obstrução urbana real, spoofing GNSS).

## Regras
- Dados sintéticos nunca são apresentados como validação real.
- Cenários ASAM OpenSCENARIO/OpenDRIVE quando aplicável.
- Reprodutibilidade: seeds, versões de dataset e de modelo registradas.

## Status
**NÃO IMPLEMENTADO.**
