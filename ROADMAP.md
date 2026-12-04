# ROADMAP — FASE 0 A FASE 6

## Premissas transversais

- **Nada fictício**: cada fase declara o que é padrão, o que é experimental e o que é dependência de pesquisa.
- **AGU como camada de controle**: o repositório `LOWDATAESC/AGU` é tratado como camada de automação whitelabel de referência, sujeita a auditoria e isolamento de falhas, não como fonte de verdade técnica automática.
- **Loop crítico local**: frenagem de emergência, desvio de obstáculo e parada semafórica nunca dependem de satélite ou órbita.
- **Latência realista**: satélites LEO têm latência de propagação típica de **20–40 ms**; o alvo é orçamento fim-a-fim medido, não promessa de zero.
- **Segurança veicular**: ISO 26262, ISO 21448/SOTIF e UNECE R157 são referências obrigatórias; o que não for certificável é marcado como **NÃO VALIDADO**.

## FASE 0 — Fundação e conformidade (semanas 1–4)

**Objetivo:** estabelecer baseline técnico, regulatório e de integração com AGU.

**Entregáveis**
1. **Matriz de requisitos regulatórios e padrões**: ISO 26262, ISO 21448/SOTIF, UNECE R157, UL 4600 quando aplicável; mapeamento de ASIL/QSafety para cada função de percepção e atuação.
2. **Auditoria do repositório AGU**: identificar contratos de API, modelo de despacho, RBAC, baseline soberano, mecanismo de auditoria e pontos de extensão para o domínio veicular.
3. **Orçamento preliminar de latência fim-a-fim**: tabela por classe de tráfego (percepção, V2X, satélite, órbita) com metas p50/p95/p99 e *deadline miss ratio* máximo.
4. **Plano de validação SOTIF**: catálogo inicial de *triggering conditions* (ex.: placa ocluída, semáforo com sol direto, GNSS degradado, perda de pacote V2X).

**Critério de saída:** matriz de requisitos aprovada; integração AGU documentada; orçamento de latência com metas mensuráveis.

**Riscos e mitigação**
- AGU sem documentação suficiente: auditoria de código e testes de contrato antes de qualquer integração.
- Requisitos regulatórios ambíguos para NTN: marcar explicitamente como **dependência de validação regulatória**.

## FASE 1 — Simulação e gêmeo digital (semanas 5–10)

**Objetivo:** validar percepção, decisão e orçamento de latência em ambiente controlado, sem alegações de campo.

**Entregáveis**
1. **Pipeline de percepção em simulador**: detecção e classificação de placas brasileiras usando **BR-RTSD40k** (41.016 imagens anotadas de placas R-*) como dataset de referência.
2. **Gêmeo digital de interseção semafórica**: integração de mensagens **SPaT/MAP** sintéticas baseadas em **SAE CTI 4501** e **ISO/CD TS 19091**, com estados e *timestamps* controlados.
3. **Modelo de canal NTN-V2X**: simulação de latência LEO, Doppler e *handover* com base em curvas publicadas (LEO: 20–40 ms de propagação; *re-sync* de 50–150 ms).
4. **Relatório de lacunas**: o que o simulador não captura (térmica orbital, radiação, obstrução urbana real, spoofing GNSS).

**Critério de saída:** pipeline reprodutível; métricas de detecção/classificação com confiança calibrada; orçamento de latência simulado documentado.

**Dependências:** GPU/SoC de desenvolvimento; datasets licenciados; ferramentas de simulação ASAM OpenSCENARIO/OpenDRIVE quando aplicável.

## FASE 2 — Edge veicular e percepção embarcada (semanas 11–18)

**Objetivo:** levar percepção e decisão de baixo nível para plataforma embarcada real.

**Entregáveis**
1. **Plataforma embarcada**: SoC de alto desempenho (classe Jetson Orin/Thor ou equivalente) com middleware **AUTOSAR Adaptive**, **SOME/IP** e **DDS** para comunicação determinística.
2. **Percepção local de placas e semáforos**: modelo treinado/ajustado com BR-RTSD40k; *fallback* visual quando SPaT ausente; margem de segurança ampliada.
3. **Módulo de *deadline scheduling***: classes de tráfego com prazos rígidos (ex.: frenagem ≤ 10 ms; classificação de placa ≤ 20 ms) e *watchdog* por tarefa.
4. **Integração de primeira camada com AGU**: toda atuação simulada passa por despacho AGU; ausência de despacho válido → SAFE_STATE.

**Critério de saída:** percepção local operando em bancada; latência de inferência medida e dentro do orçamento para o *loop* crítico; AGU no caminho de controle sem *fail-open*.

**Riscos:** térmica e consumo do SoC; variabilidade de iluminação em placas brasileiras; necessidade de calibração por veículo.

## FASE 3 — Conectividade 5G NTN experimental (semanas 19–28)

**Objetivo:** validar V2X terrestre e enlace satelital experimental com métricas reais de latência e perda.

**Entregáveis**
1. **C-V2X PC5/Uu** para SPaT e BSM em ambiente de pista ou *testbed*: medir latência E2E, *jitter* e perda.
2. **Enlace 5G NTN experimental** (Release 18/19 quando disponível): medir latência de ida e volta, *handover* e comportamento sob mobilidade veicular.
3. **Orquestração de tráfego por classe**: tráfego crítico (SPaT, frenagem cooperativa) em *slice* URLLC; tráfego tolerante (mapas, atualização de modelo) em *slice* de melhor esforço.
4. **Registro de resultados NÃO VALIDADO**: tudo que depender de constelação comercial plena ou padronização 6G ainda não concluída.

**Critério de saída:** latência medida e comparada ao orçamento; política de fallback local ativada quando o enlace satelital excede o prazo.

**Nota realista:** 5G URLLC almeja latência de 1 ms, mas a latência E2E real em V2X frequentemente fica na faixa de **10–50 ms**; o sistema deve ser projetado para o valor medido, não para o valor de marketing.

## FASE 4 — Processamento orbital em bancada (semanas 29–38)

**Objetivo:** avaliar *offload* orbital para tarefas **tolerantes a latência**, nunca para o *loop* crítico.

**Entregáveis**
1. **Carga de trabalho orbital de referência**: reconciliação de mapas HD, inferência em lote de detecção de obstáculos, correções GNSS/RTK; execução em plataforma de laboratório representativa (ex.: acelerador espacial ou *edge* orbital em bancada).
2. **Medição de latência orbital fim-a-fim**: incluindo *uplink*, processamento e *downlink*; documentar que a latência orbital é **inadequada para controle de frenagem** e adequada apenas para tarefas assíncronas.
3. **Política de admissão**: somente tarefas com prazo ≥ 1 s podem ser admitidas para órbita; tarefas com prazo < 100 ms permanecem locais.
4. **Relatório de limitações**: potência, térmica, radiação e disponibilidade de enlace são marcados como **NÃO VALIDADO** até teste em órbita real.

**Critério de saída:** política de admissão orbital implementada; nenhuma tarefa crítica roteada para órbita; latência orbital medida e documentada.

## FASE 5 — Cenário real controlado (semanas 39–52)

**Objetivo:** operar em pista de teste e vias controladas com veículo instrumentado, coletando evidência de segurança.

**Entregáveis**
1. **Veículo de teste instrumentado**: câmeras, LiDAR, radar, GNSS/RTK, OBU C-V2X, SoC embarcado e *logger* de dados com *timestamping* sincronizado.
2. **Campanha de testes em pista**: placas brasileiras reais, interseções semafóricas com SPaT, cenários de oclusão, chuva e GNSS degradado; cenários derivados de SOTIF.
3. **Testes em via pública controlada**: apenas com motorista de segurança e ODD restrito; registro de cada intervenção e de cada bloqueio AGU.
4. **Métricas de segurança**: *deadline miss ratio*, falsos positivos/negativos de placas, tempo de reação a SPaT, número de transições para SAFE_STATE.

**Critério de saída:** evidência de que o sistema respeita o orçamento de latência no mundo real; nenhuma violação de política AGU; relatório de incidentes e quase-acidentes.

**Riscos:** variabilidade climática; disponibilidade de interseções conectadas; comportamento imprevisível de outros usuários da via.

## FASE 6 — Operação supervisionada e homologação (após semana 52)

**Objetivo:** transição para operação supervisionada com evidência contínua de segurança.

**Entregáveis**
1. **Monitoramento em serviço (ISMR)**: coleta contínua de métricas de segurança, *edge cases* e desvios de política; integração com AGU para auditoria WORM.
2. **Processo de atualização OTA assinada**: *rollback* automático em caso de regressão de segurança; nenhuma atualização sem validação prévia em gêmeo digital.
3. **Dossiê de homologação**: evidência de conformidade com ISO 26262, SOTIF e UNECE R157 no escopo declarado; itens fora do escopo explicitamente listados como **NÃO CERTIFICADO**.
4. **Plano de expansão de ODD**: ampliação condicionada a dados de campo, não a narrativa de marketing.

**Critério de saída:** operação supervisionada com *safety case* vivo; aprovação regulatória local quando aplicável.
