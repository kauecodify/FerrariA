# Arquitetura de referência fim-a-fim

Status: ESPECIFICAÇÃO. Nenhum componente descrito aqui está validado em campo; rótulos de maturidade acompanham cada bloco.

## 1. Domínio veículo

| Bloco | Função | Padrões/tecnologia | Maturidade |
|---|---|---|---|
| Sensores | Câmera (RGB+HDR), radar (múltiplo), LiDAR, GNSS/RTK, IMU, odômetro de roda | Interfaces automotivas (GMSL2/PCIe/CAN-FD) | COMPONENTE COMERCIAL — integração a validar |
| ECU/SoC | Computação embarcada de percepção e decisão | SoC classe Jetson Orin/Thor ou equivalente automotivo | COMPONENTE COMERCIAL — térmica/consumo a medir |
| Middleware | Barramento determinístico de mensagens | AUTOSAR Adaptive, SOME/IP, DDS (QoS por prazo) | PADRÃO — perfil de QoS a calibrar |
| IA embarcada | Detecção de placas, semáforos, obstáculos; predição de estado de semáforo | Modelos quantizados (INT8) com runtime de inferência embarcada | INTERFACE EXPERIMENTAL — métricas a medir |
| Atuadores | Aceleração, frenagem, direção | Via ECU de veículo (CAN-FD/FlexRay), fail-safe mecânico | DEPENDE DE FABRICANTE — contrato de atuação a definir |
| Watchdog | Monitoramento de prazos e sanidade por tarefa | Timer externo + watchdog de software por classe | PADRÃO |

## 2. Domínio rede

| Bloco | Função | Padrões | Maturidade |
|---|---|---|---|
| V2X direto | SPaT/MAP/BSM entre veículo e infraestrutura | C-V2X PC5; SAE CTI 4501; ISO/CD TS 19091 | PADRONIZADO — campo depende de RSU |
| 5G NTN | Enlace satelital complementar | 3GPP Release 17/18 (NTN NR) | EXPERIMENTAL — maturidade comercial parcial |
| Edge/MEC | Pré-processamento de baixa latência | ETSI MEC | PADRÃO — latência a medir |
| Slicing | Classes de tráfego com QoS distinta | 3GPP URLLC/eMBB | PADRÃO — operação real a validar por operadora |
| 6G | Não usado no escopo atual | Sem padronização concluída | FORA DO ESCOPO ATUAL |

## 3. Domínio órbita

| Bloco | Função | Restrição física | Maturidade |
|---|---|---|---|
| Carga computacional | Inferência em lote, reconciliação de mapas, cache preditivo | Potência térmica e radiativa limitadas | DEPENDÊNCIA DE HARDWARE ORBITAL REAL |
| Downlink/uplink | Troca assíncrona com veículo via NTN | Propagação LEO 20–40 ms típica; disponibilidade de visada variável | EXPERIMENTAL |
| Cache preditivo | Pré-posicionamento de mapas/SPaT previsto | Validade temporal curta; requer Política de expiração | INTERFACE EXPERIMENTAL |
| Política de admissão | Só tarefas com prazo ≥ 1 s saem do veículo | Latência orbital inadequada para loop crítico | ESPECIFICADO NESTE REPO |

## 4. Domínio nuvem/edge terrestre

- Orquestração de frota e de modelos (versionamento, rollout canário, rollback).
- Gêmeo digital calibrado com dados de pista (separado de dados sintéticos por rotulagem).
- Pipeline de dados de telemetria com auditoria WORM.

## 5. Camada de automação AGU

- Despacho único de atuação: toda ordem de controle passa por política AGU (ver `docs/integracao-agu.md`).
- RBAC + baseline soberano + fail-closed → SAFE_STATE.
- Auditoria WORM de cada despacho.
- Isolamento: AGU roda em processo/partição própria; falha de percepção nunca derruba AGU; falha de AGU sempre resulta em SAFE_STATE.

## 6. Diagrama fim-a-fim com prazos

```text
[Câmera/Radar/LiDAR/GNSS] --(5-15 ms)--> [Pré-processamento embarcado]
        --(10-30 ms)--> [Inferência local] --(5-15 ms)--> [Decisão de baixo nível]
        --(despacho AGU, <2 ms alvo local)--> [Atuadores]
                                 |
                                 +--> (se prazo >= 1 s) [Uplink NTN] --(20-40 ms prop.)-->
                                      [Processamento orbital] --(>= 1 s total)--> [Downlink/Cache]
```

Qualquer etapa que exceda seu prazo aciona *deadline miss* e o *fallback* correspondente (local seguro).
