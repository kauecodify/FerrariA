# Orçamento de latência fim-a-fim

Toda latência abaixo é **meta de projeto a ser medida**, não capacidade garantida. Valores são faixas de referência construídas de literatura pública e devem ser substituídos por medições de bancada e campo conforme `ROADMAP.md`.

## 1. Classes de tráfego

| Classe | Exemplos | Prazo (deadline) | Política de fallback |
|---|---|---|---|
| C0 — crítico | frenagem de emergência, desvio de obstáculo | ≤ 10 ms | sempre local; nunca sai do veículo |
| C1 — percepção semafórica | SPaT/MAP, leitura de semáforo | ≤ 50 ms | fallback visual local |
| C2 — percepção de sinalização | detecção/classificação de placas | ≤ 20 ms | sempre local |
| C3 — cooperativo | BSM, CPM, frenagem cooperativa | ≤ 100 ms | ignorar mensagem e operar com sensores próprios |
| C4 — situacional | mapa HD delta, RTK | ≤ 1 s | usar último dado válido com expiração |
| C5 — assíncrono | atualização de modelo, reconciliação orbital | ≥ 1 s | admissível para órbita |

**Regra de ouro:** se o prazo da tarefa for menor que a latência do enlace, a tarefa não sai do veículo.

## 2. Metas por etapa (referência)

| Etapa | Faixa típica | p50 alvo | p95 alvo | p99 alvo | Fonte de variação |
|---|---|---|---|---|---|
| Sensor → pré-processamento | 5–15 ms | a medir | a medir | a medir | SoC, carga térmica |
| Inferência de percepção local | 10–30 ms | a medir | a medir | a medir | modelo, quantização, fila |
| Decisão + atuação (loop crítico) | 5–15 ms | a medir | a medir | a medir | CAN-FD, ECU |
| Despacho AGU (checagem local) | < 2 ms | a medir | a medir | a medir | complexidade da política |
| C-V2X PC5 (SPaT/BSM) | 10–20 ms | a medir | a medir | a medir | canal, densidade |
| Uplink NTN (propagação LEO) | 20–40 ms | a medir | a medir | a medir | elevação, Doppler |
| Handover / re-sincronização LEO | 50–150 ms | — | — | — | inviabiliza C0–C3 |
| Processamento orbital fim-a-fim | ≥ 1 s | a medir | a medir | a medir | visada, carga orbital |

## 3. Métricas obrigatórias

- **deadline miss ratio**: fração de execuções acima do prazo da classe; limite máximo por classe definido em FASE 0 após medições iniciais.
- **jitter**: desvio-padrão e máximo observado por etapa.
- **p50/p95/p99**: por etapa e fim-a-fim, por classe de tráfego.
- **fallback rate**: frequência de transições para modo local seguro por causa (perda de enlace, deadline, política AGU).

## 4. Jitter e perda

- Perda de pacote V2X/NTN: assumir perda não nula; cada mensagem carrega *validity timeout*; após expiração, o dado é descartado e o sistema opera com o último estado válido dentro do prazo ou com fallback.
- Doppler e handover NTN: tratados como eventos de indisponibilidade temporária, nunca como degradação aceitável para C0–C3.
- Congestionamento de rede: classes C4/C5 são precedidas por C0–C3; sem QoS contratada medida, C4/C5 não têm SLA.

## 5. Fallback local

Quando satélite/órbita/edge não cumprirem o deadline:

1. A tarefa é cancelada no transporte (o resultado tardio é descartado, nunca aplicado).
2. O veículo segue com inferência local e último estado válido.
3. O evento é registrado com causa, duração e rótulo `CAMPO` ou `BANCADA`.
4. Se a degradação persistir além do limite da classe, transição para SAFE_STATE via AGU.

## 6. Processo de medição

- Bancada (FASE 2): medição com instrumentação por etapa (clock monotônico, timestamps sincronizados por PTP/GNSS).
- Testbed (FASE 3): medição E2E de V2X e NTN com tráfego de fundo representativo.
- Pista (FASE 5): re-medição com o veículo real; qualquer divergência > 20% da meta aciona revisão do orçamento.

Nenhuma meta p50/p95/p99 pode ser publicada externamente sem medição com rótulo `BANCADA` ou superior.
