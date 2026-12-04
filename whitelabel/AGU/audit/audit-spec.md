# Especificação da trilha de auditoria WORM — whitelabel AGU

Status: ESPECIFICAÇÃO. Implementação pendente; nenhum evento está sendo capturado ainda.

## 1. Propriedades

- **Append-only**: nenhum registro pode ser alterado ou removido.
- **Ordenável**: cada registro tem timestamp sincronizado (PTP no veículo; fonte a definir em campo) e número de sequência monótono.
- **Verificável**: cadeia de hashes (`prev_hash`, `hash`) por registro; verificação local no boot.
- **Completa**: todo despacho gera exatamente um registro, aprovado ou não.

## 2. Esquema do registro

| Campo | Tipo | Descrição |
|---|---|---|
| seq | uint64 | sequência monótona por veículo |
| timestamp | int64 (ns) | relógio sincronizado |
| tenant | string | tenant whitelabel |
| vehicle_id | string | identificador do veículo |
| scene_id | string | cenário/interseção |
| perception_sources | array | fontes que geraram a evidência |
| confidence | float 0–1 | confiança calibrada |
| data_age_ms | uint32 | idade do dado de percepção |
| policy_hash | string | sha256 da política aplicada |
| rbac_result | enum | authorized / denied |
| sovereign_baseline | bool | exigência AGU |
| decision | enum | APPROVE / REJECT / ESCALATE |
| deadline_ms | uint32 | prazo do despacho |
| deadline_met | bool | se a resposta chegou dentro do prazo |
| origin_label | enum | SIMULACAO / BANCADA / PISTA / CAMPO |
| prev_hash / hash | hex | encadeamento de integridade |

## 3. Acesso e retenção

- Leitura exige RBAC; exportação gera registro de acesso.
- Retenção definida por política do tenant; padrão sugerido: conforme exigência regulatória local (a definir por jurisdição — ver `docs/limitacoes-dependencias.md`).
- Armazenamento: local no veículo (buffer protegido) com sincronização assíncrona (classe C5) para a nuvem/edge; perda de conectividade nunca implica perda de registros locais.

## 4. Eventos além do despacho (obrigatórios)

- Transições para SAFE_STATE e causa raiz.
- Deadline misses por classe de tráfego.
- Bloqueios de política (condição disparada).
- Intervenções do motorista.
- Rollbacks OTA e mudanças de política (hash anterior → novo hash).
