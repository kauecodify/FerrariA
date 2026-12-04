# Segurança funcional, SOTIF e proteção

## 1. Normas de referência

| Norma | Escopo neste projeto | Status |
|---|---|---|
| ISO 26262 | Segurança funcional: HARA, classificação ASIL por função, requisitos de hardware/software, safety case | EM ANDAMENTO — não presumida |
| ISO 21448 (SOTIF) | Condições de disparo (*triggering conditions*), cenários de desempenho insuficiente, validação por cenário | EM ANDAMENTO |
| UNECE R157 | ALKS: aplica-se somente se/ quando o ODD incluir ALKS | FORA DO ESCOPO ATUAL, reavaliar por fase |
| UL 4600 | Safety case para produtos autônomos | Referência documental |
| SAE CTI 4501 / ISO/CD TS 19091 | Mensagens SPaT/MAP | PADRONIZADO |
| UNECE R155/R156 | Cibersegurança de veículo e gestão OTA | Referência obrigatória para OTA |

## 2. Mapeamento ASIL preliminar (a validar em HARA)

| Função | ASIL preliminar | Justificativa |
|---|---|---|
| Frenagem de emergência local | A definir em HARA | Evitação de colisão; depende de análise formal |
| Desvio de obstáculo | A definir em HARA | Manobra dinâmica |
| Respeito a semáforo/placa | A definir em HARA | Função informativa com consequência de controle |
| Reconciliação orbital de mapas | QM esperado | Não atua no loop crítico |

Nenhum ASIL é declarado formalmente sem HARA documentada; todos os valores acima são **preliminares/NÃO VALIDADO**.

## 3. Modelo de controle e limites de autoridade da IA

- Toda atuação passa pelo **despacho AGU** (fail-closed). Ausência de política válida → SAFE_STATE.
- Limites de autoridade: aceleração/frenagem/direção têm cotas máximas por classe de cenário, definidas em política versionada e verificadas no despacho.
- O modelo de IA **propõe**, nunca **atua**: a decisão final é um verificador determinístico + política AGU.
- Explicabilidade: cada despacho registra a evidência de percepção (confiança, fonte, idade do dado) que motivou a proposta.

## 4. Fallback e estados de segurança

- **SAFE_STATE**: redução gradual de velocidade, manutenção de faixa com limites conservadores, sinalização de emergência, parada em local permitido quando viável.
- **Mínimo risco**: se o motorista não retomar o controle no tempo definido em política, o veículo converge para parada controlada.
- Watchdog por tarefa: ausência de *heartbeat* dentro do prazo da classe implica transição imediata.

## 5. Proteção contra ataques

| Vetor | Defesa |
|---|---|
| Spoofing de GNSS | Monitoramento de consistência RAIM/cross-check com odometria e mapa; rejeição de solução inconsistente; NÃO VALIDADO sem campanha de campo |
| Spoofing de sensores (físico/adversarial) | Fusão multi-sensor com discrepância mínima exigida entre modalidades; confiança calibrada |
| Spoofing V2X | Autenticação de mensagens (SCMS/CCMS conforme jurisdição — dependência regulatória local); validação de plausibilidade |
| Injeção de política AGU | Política assinada, hash registrado em auditoria WORM, RBAC obrigatório |
| Comprometimento de modelo | Modelos assinados; verificação de integridade no boot; rollback automático |

## 6. OTA

- Atualizações assinadas (cadeia de confiança de chave a chave), staging por frota, *canary*, rollback automático em regressão de métricas de segurança.
- Conformidade com UNECE R156 (SUMS) como referência; certificação não presumida.

## 7. Registro de eventos

- Auditoria WORM para: despachos, bloqueios de política, transições de estado, deadline misses, intervenções do motorista.
- Retenção e acesso definidos por política AGU; sem exportação sem RBAC.
