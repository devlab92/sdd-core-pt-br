---
name: handoff
description: Multi-agent handoff state machine (DEV → READY_FOR_DEPLOY → DEPLOYED) for workflows where one AI develops and another deploys. Use when coordinating work across agents or sessions.
---

# Skill: Handoff Multi-Agente

> Coordena trabalho entre agentes/sessões para que nada seja implantado por surpresa e o
> estado nunca seja ambíguo. Use para workflows com duas IAs (ex.: um agente de dev + um
> agente de deploy) ou trabalho de longa duração passado entre sessões.

## Máquina de estados

```
DEV ──▶ READY_FOR_DEPLOY ──▶ DEPLOYED
 │              │                 │
 └── blocked ◀──┘        rollback ┘
```

| Estado | Significado | Quem age em seguida |
|-------|---------|---------------|
| `DEV` | Implementação em andamento | Agente de dev |
| `READY_FOR_DEPLOY` | Pós-auditoria verde, commitado, docs + CHANGELOG atualizados | Humano aprova → agente de deploy |
| `DEPLOYED` | No ar e testado (smoke test) | — |
| `blocked` | Realidade contradisse o plano / checagem falhou | Humano |

## Registro de handoff

Rastreie o estado no topo do plano ativo (ou em `plans/active/<feature>.handoff.md`):

```markdown
Status: READY_FOR_DEPLOY
Handoff-from: dev-agent (sessão 2026-07-22)
Commit: <sha>
Verificado: lint ✅  types ✅  tests ✅  build ✅
Notas: <qualquer coisa que o próximo agente precise saber>
Comando de deploy: <comando exato, preenchido a partir de AGENTS.md §13>
```

## Regras
- Só mova para `READY_FOR_DEPLOY` depois de o Estágio 5 (Post-Audit) estar totalmente verde.
- **Deploy é sempre um passo aprovado por humano** — o agente de deploy espera um "vai" explícito.
- Em `blocked`, escreva o motivo e pare. Nunca contorne uma contradição.
- Um handoff deve ser autocontido: o agente que recebe não deve precisar de nada além do
  registro + o repositório.
