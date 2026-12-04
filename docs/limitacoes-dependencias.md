# Limitações explícitas e dependências não fictícias

Este documento é a lista oficial de limitações do projeto. Cada item indica o que **não** pode ser afirmado, por que, e qual evidência é necessária para reclassificar o status. Qualquer material que contradiga este documento deve ser tratado como **NÃO VALIDADO**.

## 1. O que a 6G ainda não padroniza

| Item | Situação real | Consequência para o projeto |
|---|---|---|
| Especificação 6G (3GPP) | A 6G está em fase de pesquisa/estudos preliminares; sem Release de especificação concluída | Todo uso do termo 6G neste repositório é rotulado **DEPENDÊNCIA DE PESQUISA / FORA DO ESCOPO ATUAL** |
| Interface rádio 6G | Não definida | Nenhum requisito de latência/throughput pode ser atribuído a "6G" |
| NTN de próxima geração | Evolução a partir de 5G NTN (Rel-17/18), ainda em evolução | Projeto usa 5G NTN como base experimental, nunca "6G" |
| KPIs prometidos em literatura (Tbps, sub-ms) | Não são normas nem resultados medidos em campo veicular | Proibido citar KPIs 6G como requisito ou meta |

**Reclassificação:** somente quando houver Release 3GPP publicada com specs estáveis e equipamento comercial disponível.

## 2. O que depende de constelação e hardware orbital real

| Item | Limitação | Evidência necessária |
|---|---|---|
| Órbita real | Não há carga computacional automotiva em órbita neste projeto; todo processamento orbital é **bancada** | Teste em voo com carga real (partner de constelação) |
| Latência orbital fim-a-fim | Faixas (≥ 1 s) são referências de propagação LEO + filas; não são medições | Medição com enlace real, com rótulo `CAMPO` |
| Visada de satélite | Disponibilidade intermitente; não é garantia de serviço contínuo | Estatísticas de visada por região, com SLA contratado ou ausência declarada |
| Potência/térmica orbital | NÃO VALIDADO: envelope térmico e energético de cargas em órbita é específico de cada satélite | Dados do provedor orbital + teste em voo |
| Radiação | NÃO VALIDADO: efeitos de radiação sobre aceleradores de IA em LEO | Qualificação de hardware espacial |
| Doppler/handover | Faixas 20–40 ms (propagação) e 50–150 ms (re-sync) são literais de literatura, não medições próprias | Campanha FASE 3 |
| GNSS/RTK via satélite | Correções dependem de serviço PPP-RTK comercial com disponibilidade regional | SLA do provedor; degradação urbana a medir |

## 3. O que depende de regulamentação local

| Item | Dependência |
|---|---|
| UNECE R157 (ALKS) | Aplica-se apenas se o ODD incluir ALKS; homologação depende do país de operação |
| UNECE R155/R156 | Cibersegurança e gestão OTA: processo de CSMS/SUMS precisa estar implementado e auditado |
| V2X (SCMS/CCMS) | Autenticação de mensagens V2X depende de Autoridade de Certificação nacional; no Brasil não há infraestrutura pública estabelecida para SCMS/CCMS — **DEPENDÊNCIA REGULATÓRIA** |
| Pilotagem em via pública | Requer autorização das autoridades de trânsito locais; sem autorização, testes limitados a pista fechada |
| Uso de espectro (C-V2X PC5, 5G NTN) | Homologação de rádio e licenciamento local (ANATEL no Brasil) |
| Proteção de dados de telemetria | LGPD/GDPR conforme jurisdição; política de retenção no AGU |

## 4. O que não pode ser garantido sem teste de campo

| Afirmação proibida sem campo | Motivo |
|---|---|
| "O sistema respeita o orçamento de latência em operação real" | Simulação não captura obstrução urbana, interferência, térmica real, comportamento de operadoras |
| "Detecção de placas funciona em qualquer iluminação/clima" | Datasets (inclusive BR-RTSD40k) têm distribuição limitada; SOTIF exige campanha com cenários reais |
| "O fallback local é seguro em todas as falhas" | Requer injeção de falhas em pista e análise HARA formal |
| "Precisão de X%" sem rótulo de origem | Toda métrica deve carregar rótulo `SIMULAÇÃO`/`BANCADA`/`PISTA`/`CAMPO` |
| "Certificado ISO 26262 / SOTIF" | Certificação exige processo formal, avaliação independente e safety case auditado |

## 5. Dependências de terceiros

| Dependência | Tipo | Risco |
|---|---|---|
| SoC automotivo (classe Orin/Thor) | Comercial | Lead time, thermal design power, disponibilidade |
| OBU C-V2X e módulos NTN | Comercial experimental | Maturidade variável; NTN veicular ainda em rollout inicial |
| RSU/interseções conectadas com SPaT | Infraestrutura pública/privada | Escassez; depende de municípios/operadoras |
| Constelação LEO com serviço NTN | Comercial experimental | Cobertura, SLA e pricing indefinidos para uso veicular |
| Dataset BR-RTSD40k | Público/acadêmico | Licença e distribuição de classes a verificar antes de uso comercial |
| Simulador (ASAM OpenSCENARIO/OpenDRIVE) | Comercial/open source | Fidelidade do modelo de canal NTN é limitada |
| AGU (LOWDATAESC/whitelabels/AGU) | Repositório externo | Auditoria pendente; sem auditoria, integração bloqueada |

## 6. Regras de rotulagem (obrigatórias em todo o projeto)

1. Toda métrica carrega rótulo de origem: `SIMULAÇÃO`, `BANCADA`, `PISTA`, `CAMPO` ou `NÃO VALIDADO`.
2. Dados sintéticos nunca são apresentados como validação real, nem misturados sem rótulo explícito de proporção e método.
3. Faixas numéricas de normas externas só podem ser citadas com fonte verificável; caso contrário: "a medir".
4. Qualquer afirmação sem evidência registrada neste repositório é automaticamente `NÃO VALIDADO`.
5. Promoções de status (`NÃO VALIDADO` → `BANCADA` → `PISTA` → `CAMPO`) exigem evidência anexada em `validation/` e revisão em PR.
