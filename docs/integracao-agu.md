# Integração com AGU (LOWDATAESC — whitelabels/AGU)

## 1. Princípios

- O AGU é **camada de automação/controle whitelabel de referência**, não fonte de verdade técnica automática. Antes de qualquer integração é obrigatório:
  1. **Auditar** o repositório: contratos de API, modelo de despacho, RBAC, baseline soberano, mecanismo de auditoria, tratamento de erro, política de retry.
  2. **Versionar** a integração (contratos com *hash* e changelog).
  3. **Isolar falhas**: AGU em processo/partição própria; timeout de despacho; falha do AGU nunca resulta em atuação, sempre em SAFE_STATE.
- Nenhum dado do AGU entra no loop crítico local sem teste de contrato aprovado.

## 2. Contrato de despacho (versão 0 — a validar contra auditoria real do AGU)

**Status: RASCUNHO/NÃO VALIDADO.** O contrato abaixo é um *spec* inicial que deve ser reconciliado com a API real do AGU após auditoria.

```json
{
  "dispatch_request_v0": {
    "tenant": "string",
    "vehicle_id": "string",
    "scene_id": "string",
    "proposal": {
      "action": "ACCELERATE|BRAKE|STEER|MAINTAIN",
      "limits": { "lat_mps2": 0.0, "brake_mps2": 0.0, "steer_deg": 0.0 },
      "evidence": {
        "perception_sources": ["camera", "lidar", "radar", "gnss", "spat"],
        "confidence": 0.0,
        "data_age_ms": 0,
        "origin_label": "SIMULACAO|BANCADA|PISTA|CAMPO"
      }
    },
    "policy_hash": "sha256:..."
  },
  "dispatch_response_v0": {
    "decision": "APPROVE|REJECT|ESCALATE",
    "sovereignBaseline": true,
    "rbac": "authorized|denied",
    "applied_policy_hash": "sha256:...",
    "audit_id": "string",
    "deadline_ms": 0
  }
}
```

Regras:
- Se `decision != APPROVE` **ou** o tempo de resposta exceder `deadline_ms` → SAFE_STATE.
- `audit_id` é gravado em auditoria WORM com timestamp, percepção de origem, regra aplicada, confiança e resultado RBAC.
- Política de controle é assinada e versionada; o veículo recusa política com hash desconhecido.

## 3. Deploy e rollback

- A camada AGU é deployada separadamente do stack veicular; nenhuma atualização de AGU pode alterar semântica de política sem nova rodada de testes de contrato.
- Rollback: versão anterior da política permanece assinada e pronta; rollback aciona re-execução dos testes de contrato antes de retorno ao serviço.
- Feature flags: funcionalidades veiculares novas entram desabilitadas e são habilitadas por frota/tenant conforme evidência.

## 4. Testes de contrato

Local: `agu-integration/contract-tests/`. Obrigações:

1. Todo despacho APPROVE/REJECT/ESCALATE tem resposta dentro de `deadline_ms` (bancada).
2. Falha do AGU (timeout, resposta inválida, política desconhecida) → SAFE_STATE em todos os casos (sem fail-open).
3. Auditoria: cada despacho gera `audit_id` verificável.
4. RBAC negativo: requisição sem `sovereignBaseline` ou com papel não autorizado é sempre rejeitada.
