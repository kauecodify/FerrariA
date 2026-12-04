# connectivity/cv2x — C-V2X PC5/Uu

## Objetivo
Comunicação V2X direta para SPaT/MAP/BSM/CPM com infraestrutura e outros veículos.

## Padrões
- C-V2X PC5 (3GPP); SAE CTI 4501 (SPaT/MAP); ISO/CD TS 19091.
- Autenticação de mensagens: SCMS/CCMS conforme jurisdição — **DEPENDÊNCIA REGULATÓRIA** (ver `docs/limitacoes-dependencias.md`).

## Requisitos
1. Classe de tráfego C1 (SPaT, prazo alvo ≤ 50 ms) e C3 (BSM/CPM, prazo alvo ≤ 100 ms) — metas a medir em testbed.
2. Toda mensagem carrega *validity timeout*; mensagem vencida é descartada.
3. Mensagem inválida/inautenticável é descartada e registrada.
4. Perda de V2X nunca degrada o loop crítico — fallback é sensor local.

## Status
**NÃO IMPLEMENTADO / EXPERIMENTAL.** Latência E2E real frequentemente fica em 10–50 ms em testbeds; projetar para o valor medido, não para o valor de marketing.
