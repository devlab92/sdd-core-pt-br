# 00_workflow_guide.md — A Arquitetura de 3 Camadas

> Um mapa de como o sdd-core é organizado, para que um novo agente entenda o sistema em
> uma única leitura. Tudo no framework pertence a uma das três camadas.

---

```
┌──────────────────────────────────────────────────────────────┐
│  CAMADA 1 — INTELLIGENCE  (o cérebro: o que pensar, em ordem)  │
│                                                                │
│   AGENTS.md ............. regras canônicas (fonte única)       │
│   CODING_PHILOSOPHY.md .. o modelo de pensamento de 4 camadas   │
│   sdd.config.md ......... modo de operação (economy/balanced/full)│
│   CLAUDE.md / GEMINI.md / .cursorrules .. espelhos finos → AGENTS │
│   sdd_summary/ .......... base de conhecimento viva + memória   │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  CAMADA 2 — SKILLS  (as mãos: como executar com confiabilidade) │
│                                                                │
│   .agents/skills/quality-gate ...... o pipeline de 6 estágios  │
│   .agents/skills/spec-first ........ a spec de 6 elementos       │
│   .agents/skills/code-standards .... refactor-or-register       │
│   .agents/skills/security-check .... auditoria de segredos/dados│
│   .agents/skills/subagent-orchestration .. delegação            │
│   .agents/skills/handoff ........... máquina de estados multi-IA │
│   plans/ ........................... os contratos de execução   │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  CAMADA 3 — DESIGN SYSTEM  (o rosto: como parece e se sente)    │
│                                                                │
│   DESIGN.md.template .... tokens semânticos, temas, WCAG, a11y  │
│   44_frontend_checklist.md .. gate de UI antes da entrega       │
└──────────────────────────────────────────────────────────────┘
```

---

## Como uma tarefa flui pelas camadas

1. **Intelligence** decide *o quê* e *em que ordem* (filosofia + config + regras).
2. **Skills** garantem *como* é feito com segurança (quality gate → spec → aprovação → build).
3. **Design System** rege *como o resultado parece* (só para projetos com frontend).

## Ordem de leitura para um agente novo em folha

1. `AGENTS.md`
2. `sdd.config.md`
3. `CODING_PHILOSOPHY.md`
4. `sdd_summary/00_index.md` → o doc de domínio relevante
5. O plano ativo em `plans/active/` (se houver)
