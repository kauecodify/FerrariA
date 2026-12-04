# whitelabel/ — Camada de automação AGU aplicada ao domínio veicular

## O que é

Esta pasta aplica a **camada de automação/controle whitelabel AGU** (`LOWDATAESC/whitelabels/AGU`) ao domínio veicular do FerrariA. O AGU é tratado como **camada de despacho de controle**, nunca como fonte de verdade técnica automática.

## Estrutura

```text
whitelabel/
├── README.md                # este arquivo
└── AGU/
    ├── README.md            # aplicação do modelo AGU ao veículo (policies, RBAC, WORM)
    ├── policies/            # políticas de controle veicular versionadas e assinadas
    ├── contracts/           # contratos de API de despacho (rascunho v0, NÃO VALIDADO)
    └── audit/               # especificação da trilha WORM
```

## Estado atual

| Item | Status |
|---|---|
| Auditoria do repositório AGU original | **PENDENTE** — integração bloqueada até conclusão |
| Contrato de despacho v0 | **RASCUNHO/NÃO VALIDADO** — a reconciliar com API real |
| Políticas veiculares | **RASCUNHO** — sem assinatura de produção |
| Testes de contrato | `agu-integration/contract-tests/` — obrigatórios antes de qualquer atuação |

## Regras de isolamento

1. O whitelabel AGU roda em processo/partição própria; falha de percepção nunca o afeta.
2. Falha do AGU (timeout, política inválida, RBAC negado) implica **SAFE_STATE** — nunca fail-open.
3. Nenhum componente do loop crítico local depende de rede para despachar: a checagem de política é local e determinística.
4. Toda mudança nesta pasta exige testes de contrato aprovados em PR.
