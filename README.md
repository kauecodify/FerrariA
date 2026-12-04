# FerrariA — IA Veicular Adaptativa com 5G NTN/6G, Processamento Orbital e Controle AGU

## 1. Visão geral

Este repositório especifica e implementa uma **IA embarcada e distribuída** para controle automotivo que se adapta a **placas de trânsito, semáforos e dados satelitais** em **cenário real**, com **processamento em órbita** para tarefas tolerantes a latência e **controle soberano sob a camada AGU** (`whitelabels/AGU` do LOWDATAESC).

O projeto **não promete latência zero**. O objetivo é **latência determinística em milissegundos**, com orçamento fim-a-fim, *jitter* controlado e **fallback local seguro** sempre que o enlace satelital ou orbital não cumprir o prazo.

## 2. Escopo realista

### 2.1. O que o sistema faz
- Detecta e classifica **placas regulamentadoras brasileiras** com dataset **BR-RTSD40k** (41.016 imagens anotadas de placas R-*) — VALIDADO EM SIMULAÇÃO/BANCADA apenas até nova evidência.
- Consome **SPaT/MAP** de interseções conectadas conforme **SAE CTI 4501** e **ISO/CD TS 19091**.
- Usa **C-V2X PC5/Uu** e **5G NTN** para conectividade veicular, com *fallback* local quando o enlace satelital excede o prazo.
- Executa **processamento orbital** apenas para tarefas assíncronas (mapas HD, reconciliação de trajetórias, inferência em lote), nunca para frenagem ou desvio de obstáculo.
- Submete toda atuação ao **despacho AGU**; ausência de política válida implica **SAFE_STATE**, nunca *fail-open*.

### 2.2. O que o sistema não faz
- Não garante latência zero nem controle em tempo real via satélite para o *loop* crítico.
- Não substitui certificação ISO 26262/SOTIF/UNECE R157; itens não validados são marcados como **NÃO VALIDADO**.
- Não assume que a 6G esteja plenamente padronizada; o que for experimental é explicitamente rotulado.

## 3. Arquitetura de referência

```text
[Veículo]
  Sensores (câmera, LiDAR, radar, GNSS/RTK)
  SoC embarcado + AUTOSAR Adaptive / SOME-IP / DDS
  Percepção local (placas, semáforo visual, obstáculos)
  Módulo de decisão de baixo nível (limites de segurança)
  Atuadores (aceleração, frenagem, direção)
        |
        | C-V2X PC5/Uu + 5G NTN
        v
[Rede e Edge]
  RSU / MEC / slicing URLLC
  Orquestração de tráfego por classe de prazo
        |
        v
[Órbita]
  Processamento em lote / cache preditivo / reconciliação de mapas
  (somente tarefas com prazo >= 1 s)
        |
        v
[AGU — camada de controle]
  Despacho único, RBAC, baseline soberano fail-closed, auditoria WORM
  Nenhuma atuação sem despacho válido
```

## 4. Orçamento de latência fim-a-fim (referência, deve ser medido)

| Etapa | Faixa típica | Observação |
|---|---|---|
| Sensor → pré-processamento embarcado | 5–15 ms | depende do SoC e da carga |
| Inferência de percepção local | 10–30 ms | classe Jetson Orin/Thor |
| Decisão de baixo nível + atuação | 5–15 ms | *loop* crítico local |
| C-V2X PC5 (SPaT/BSM) | 10–20 ms | típico em *testbeds* URLLC |
| Enlace LEO (propagação) | 20–40 ms | valor típico de LEO |
| *Handover* / re-sincronização LEO | 50–150 ms | não adequado para *loop* crítico |
| Processamento orbital (fim-a-fim) | ≥ 1 s | somente tarefas assíncronas |

**Regra de ouro:** se o prazo da tarefa for menor que a latência do enlace, a tarefa **não sai do veículo**. Todas as faixas acima são **referências a serem medidas**; nenhuma meta é assumida como garantida.

## 5. Integração com AGU

- **Ponto de entrada**: toda decisão de atuação chama o despacho AGU com contexto de *tenant*, *baseline* soberano, papel RBAC e *hash* da política vigente.
- **Fail-closed**: ausência de `sovereignBaseline: true` ou `rbac: authorized` bloqueia a atuação e transiciona para **SAFE_STATE** (redução gradual de velocidade, sinalização de emergência).
- **Auditoria WORM**: cada despacho gera registro imutável com *timestamp*, fonte de percepção, regra aplicada, confiança e resultado do RBAC.
- **Isolamento**: a camada AGU não é modificada pelo *loop* de percepção; integrações são feitas por contrato de API versionado e testadas com testes de contrato (ver `agu-integration/`).

O AGU (`LOWDATAESC/whitelabels/AGU`) é camada de automação/controle whitelabel de referência, **não fonte de verdade técnica**: deve ser auditado, versionado e isolado antes de qualquer integração (ver `docs/integracao-agu.md`).

## 6. Segurança e validação

### 6.1. Normas de referência
- **ISO 26262**: segurança funcional; classificação ASIL por função; *safety case* com análise de perigos.
- **ISO 21448 / SOTIF**: *triggering conditions* (placa ocluída, sol direto, chuva, GNSS degradado); testes baseados em cenários.
- **UNECE R157**: quando o escopo incluir ALKS; fora do escopo, declarar explicitamente.
- **SAE CTI 4501 / ISO/CD TS 19091**: interoperabilidade de interseções conectadas e mensagens SPaT/MAP.

### 6.2. Estratégia de validação
1. **Simulação**: gêmeo digital com BR-RTSD40k e SPaT sintético (rotulado `SIMULAÇÃO`).
2. **Bancada**: percepção embarcada e *deadline scheduling* (rotulado `BANCADA`).
3. **Pista de teste**: placas reais, semáforo conectado, chuva e oclusão (rotulado `PISTA`).
4. **Via pública controlada**: apenas com motorista de segurança e ODD restrito (rotulado `CAMPO`).
5. **Monitoramento em serviço**: métricas contínuas e *safety case* vivo.

**Regra de rotulagem obrigatória:** nenhum dado sintético pode ser apresentado como validação real. Toda métrica carrega rótulo de origem: `SIMULAÇÃO`, `BANCADA`, `PISTA`, `CAMPO` ou `NÃO VALIDADO`.

## 7. Estrutura do repositório

```text
/
├── README.md
├── ROADMAP.md
├── docs/
│   ├── arquitetura.md
│   ├── orcamento-latencia.md
│   ├── seguranca-sotif.md
│   ├── integracao-agu.md
│   ├── validacao-cenario-real.md
│   ├── limitacoes-dependencias.md
│   └── valuation-pre-money.md
├── perception/
│   ├── placas/          # treino, inferência e calibração com BR-RTSD40k
│   └── semaforo/        # SPaT + fallback visual
├── decision/
│   ├── low_level/       # loop crítico local
│   └── policy/          # regras de segurança e limites
├── connectivity/
│   ├── cv2x/
│   └── ntn/
├── orbital/
│   └── admission/       # política de admissão orbital
├── agu-integration/
│   ├── contract-tests/
│   └── despacho/
├── validation/
│   ├── simulacao/
│   ├── pista/
│   └── metricas/
└── infra/
    ├── ci-cd/
    └── ota/
```

## 8. Status e limitações explícitas

| Item | Status |
|---|---|
| Detecção de placas com BR-RTSD40k | **VALIDADO EM SIMULAÇÃO/BANCADA** (alvo) |
| SPaT/MAP conforme CTI 4501 | **VALIDADO EM BANCADA** (alvo); campo depende de infraestrutura local |
| C-V2X PC5/Uu | **EXPERIMENTAL**; latência a medir em *testbed* |
| 5G NTN | **EXPERIMENTAL**; depende de constelação e padronização Release 18/19 |
| 6G | **DEPENDÊNCIA DE PESQUISA**; sem padronização concluída — fora do escopo atual |
| Processamento orbital | **BANCADA**; órbita real marcada como **NÃO VALIDADO** |
| Integração AGU | **AUDITAR E TESTAR**; não assumir como verdade técnica |
| ISO 26262 / SOTIF / UNECE R157 | **EM ANDAMENTO**; certificação não presumida |

## 9. Como contribuir

1. Leia `ROADMAP.md` e `docs/arquitetura.md`.
2. Qualquer dado não verificado deve ser marcado como **NÃO VALIDADO** no código, nos *issues* e nos relatórios.
3. *Pull requests* que prometam latência zero, capacidades satelitais não demonstradas ou conformidade regulatória não comprovada serão rejeitados.
4. Testes de contrato com AGU são obrigatórios para qualquer alteração no caminho de atuação.

Este README é deliberadamente conservador: parte do que é **padronizado ou experimentalmente documentado** e trata "cenário real" como **evidência medida**, não como narrativa.
