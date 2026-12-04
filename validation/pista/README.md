# validation/pista — Testes em pista e via controlada

## Objetivo
Coletar evidência real com rótulos `PISTA` e `CAMPO`, separada de qualquer dado sintético.

## Infraestrutura
- Veículo de teste instrumentado: câmera HDR, radar, LiDAR, GNSS/RTK, IMU, OBU C-V2X, terminal NTN experimental, SoC de produção-alvo.
- Logger com timestamps sincronizados (PTP/GNSS); kill switch; motorista de segurança.
- RSU própria em pista fechada para SPaT (enquanto não houver interseções conectadas públicas).

## Campanhas
1. Placas brasileiras reais (oclusão, sol direto, chuva, desgaste).
2. Interseções com SPaT e fallback visual discrepante.
3. GNSS degradado (degradação controlada, jamais spoofing sem autorização e ambiente fechado).
4. Injeção de falhas: perda de V2X, timeout AGU, deadline miss por classe.
5. Via pública controlada: apenas com motorista de segurança, ODD restrito, registro de cada intervenção e bloqueio AGU.

## Métricas obrigatórias
- Deadline miss ratio por classe; falsos positivos/negativos de placas; tempo de reação a SPaT; transições para SAFE_STATE; intervenções por 100 km.

## Status
**NÃO INICIADO.** Depende da FASE 2 (bancada) e das autorizações locais (ver `docs/limitacoes-dependencias.md`).
