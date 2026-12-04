# Plano de validação em cenário real

## 1. Fontes de dados e rotulagem obrigatória

| Fonte | Tipo | Rótulo | Uso permitido |
|---|---|---|---|
| BR-RTSD40k (41.016 imagens, placas R-*) | Dataset público/acadêmico | `SIMULAÇÃO`/`BANCADA` | Treino e avaliação de percepção; não substitui validação em pista |
| SPaT/MAP sintético (SAE CTI 4501 / ISO/CD TS 19091) | Sintético | `SIMULAÇÃO` | Gêmeo digital de interseção; nunca alegado como campo |
| OpenSCENARIO/OpenDRIVE | Padrão de simulação | `SIMULAÇÃO` | Cenários SOTIF controlados |
| Registro de pista (logger sincronizado) | Real instrumentado | `PISTA` | Evidência de latência e percepção |
| Via pública controlada (motorista de segurança) | Real | `CAMPO` | Evidência máxima permitida no escopo atual |

Regra: dados sintéticos e reais nunca são misturados em uma mesma métrica sem rótulo de proporção e método de combinação.

## 2. Estágios e critérios de aceitação (metas quantitativas definidas após medições de bancada da FASE 2; abaixo, estrutura e direção)

| Estágio | Métrica | Critério | Status |
|---|---|---|---|
| Bancada | Latência de inferência local C2 | Dentro do prazo da classe (≤ 20 ms alvo), p99 medido | A MEDIR |
| Bancada | Deadline miss ratio C0 | 0 em ensaio de 10^5 ciclos (alvo inicial, revisável) | A MEDIR |
| Testbed V2X | Latência SPaT E2E | p95 dentro do prazo C1 (≤ 50 ms alvo) | A MEDIR |
| Testbed NTN | Latência ida+volta LEO | Registrar p50/p95/p99; comparar com faixa 20–40 ms | A MEDIR |
| Pista | Falsos negativos de placa (parada obrigatória) | Tendendo a 0 com margem definida em SOTIF | A MEDIR |
| Pista | Tempo de reação a mudança de SPaT | Dentro do orçamento C1 | A MEDIR |
| Pista | Transições para SAFE_STATE | Sem transição indevida em cenários ODD | A MEDIR |
| Campo | Intervenções do motorista por 100 km | Tendência decrescente com evidência registrada | A MEDIR |

## 3. Veículo de teste instrumentado

- Sensores: câmera (HDR), radar, LiDAR, GNSS/RTK, IMU, odometria.
- Comunicação: OBU C-V2X, terminal NTN experimental quando disponível.
- Computação: SoC embarcado de produção-alvo; logger com PTP/GNSS (timestamps sincronizados).
- Segurança: motorista de segurança com kill switch, dupla leitura de comandos de atuação.

## 4. Matriz de riscos (resumo; versão completa em governança)

| # | Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|---|
| R1 | AGU sem documentação/contratos estáveis | Média | Alto | Auditoria prévia + testes de contrato; integração bloqueada até aprovação |
| R2 | NTN veicular indisponível ou sem SLA | Alta | Médio | Arquitetura com NTN como complemento, não dependência |
| R3 | Sem interseções conectadas para teste | Alta | Médio | Gêmeo digital + RSU própria em pista fechada |
| R4 | Degradação de percepção sob clima/luz brasileira | Alta | Alto | Campanha SOTIF; ODD restrito até evidência |
| R5 | Spoofing GNSS em teste de campo | Baixa | Alto | Monitoramento de consistência; cenários controlados |
| R6 | Térmica do SoC em operação contínua | Média | Alto | Teste de endurance em bancada; throttling com degradação de ODD |
| R7 | Regulamentação (R157/R155, ANATEL, trânsito) | Média | Alto | Jurídico por fase; escopo declarado por país |
| R8 | Deriva de modelo em produção | Média | Alto | Monitoramento ISMR, rollback automático |

## 5. Plano de homologação

1. **Safety case** estruturado (ISO 26262 + SOTIF) com evidência por estágio, mantido em `validation/`.
2. **Dossiê técnico**: HARA, requisitos de segurança, resultados rotulados, análise de confiança calibrada.
3. **Homologação veicular**: apenas do escopo efetivamente implementado (ex.: assistência, não ALKS, até evidência contrária).
4. **Itens fora do escopo** listados explicitamente como NÃO CERTIFICADO (ver `docs/limitacoes-dependencias.md`).
