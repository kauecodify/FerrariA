# AGU no FerrariA — aplicação da camada whitelabel de controle veicular

Status: **RASCUNHO / NÃO VALIDADO** — aguarda auditoria do repositório original `LOWDATAESC/whitelabels/AGU` antes de qualquer integração real.

## 1. Papel da camada

O AGU é o **único caminho de despacho de atuação** do veículo. O fluxo é:

```text
[Percepção local] -> [Verificador determinístico] -> [DESPACHO AGU] -> [Atuadores]
                                                       |
                                    falha/timeout/RBAC negado
                                                       v
                                                  [SAFE_STATE]
```

## 2. Políticas de controle (`policies/`)

Políticas são documentos assinados, versionados por hash, com:

- **Limites de autoridade da IA**: cotas máximas de aceleração, frenagem e direção por classe de cenário (valores definidos em HARA; nenhum valor declarado aqui sem HARA — `NÃO VALIDADO`).
- **Condições de bloqueio**: dado de percepção vencido, confiança abaixo do limiar da classe, GNSS inconsistente, sem despacho válido.
- **Regras de SAFE_STATE**: velocidade alvo, sinalização de emergência, critério de parada controlada.
- **RBAC**: papéis autorizados por tenant; requisições sem `sovereignBaseline: true` são sempre rejeitadas.

Exemplo de estrutura (rascunho, sem valores operacionais):

```yaml
policy: vehicle-control
version: 0.1.0
status: DRAFT
authority_limits:
  acceleration_mps2: TO_DEFINE_HARA
  braking_mps2: TO_DEFINE_HARA
  steer_deg: TO_DEFINE_HARA
block_conditions:
  - evidence.data_age_ms > class_deadline
  - evidence.confidence < class_threshold
  - gnss_consistency == false
safe_state:
  behavior: gradual_slowdown_and_stop_when_feasible
  hazard_lights: true
rbac:
  required_sovereign_baseline: true
  allowed_roles: [vehicle-controller]
```

## 3. Contrato de despacho (`contracts/`)

Ver `docs/integracao-agu.md` para o contrato completo v0 (`dispatch_request_v0`/`dispatch_response_v0`). Regras invioláveis:

1. `decision != APPROVE` **ou** resposta acima de `deadline_ms` → SAFE_STATE.
2. Toda resposta carrega `audit_id` gravado em auditoria WORM.
3. Política com hash desconhecido é recusada pelo veículo.

## 4. Auditoria (`audit/`)

Cada despacho registra, em armazenamento WORM (append-only):

| Campo | Conteúdo |
|---|---|
| timestamp | relógio sincronizado (PTP/GNSS) |
| scene_id / vehicle_id / tenant | contexto |
| perception_sources + confidence + data_age_ms | evidência |
| policy_hash | versão exata da política aplicada |
| rbac_result | authorized/denied |
| decision | APPROVE/REJECT/ESCALATE |
| origin_label | SIMULACAO/BANCADA/PISTA/CAMPO |

Acesso à trilha exige RBAC; sem exportação sem autorização registrada.

## 5. Deploy e rollback

- Políticas e o whitelabel AGU são deployados **separadamente** do stack de percepção.
- Rollback: versão anterior da política permanece assinada e disponível; rollback exige reexecução dos testes de contrato.
- Feature flags por tenant/frota; funcionalidades novas entram desabilitadas.

## 6. Antes de integrar (checklist bloqueante)

1. Auditoria do código e contratos reais do AGU concluída.
2. Testes de contrato (`agu-integration/contract-tests/`) executando contra instância de referência.
3. Definição de `deadline_ms` do despacho com medição (ver `docs/orcamento-latencia.md`).
4. HARA concluída para os limites de autoridade.
