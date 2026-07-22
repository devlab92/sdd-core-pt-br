---
name: quality-gate
description: The central 6-stage pipeline every non-trivial task runs through — Pre-Audit → Spec → Approval → Implement → Post-Audit → Gate. Use this for any change beyond a trivial one-liner.
---

# Skill: Quality Gate (Pipeline de 6 Estágios)

> Este é o **sistema nervoso central** do sdd-core. Toda mudança não-trivial flui por estes
> seis estágios, em ordem. O Estágio 3 (Approval) é uma parada obrigatória; o deploy no
> Estágio 6 é a única outra parada obrigatória.

```
┌────────────┐   ┌──────────┐   ┌────────────┐   ┌────────────┐   ┌────────────┐   ┌───────────┐
│ 1 PRE-AUDIT│ → │ 2 SPEC   │ → │ 3 APPROVAL │ → │ 4 IMPLEMENT│ → │5 POST-AUDIT│ → │ 6 GATE    │
│ Carrega ctx│   │ Desenha  │   │ Usuário    │   │ Rastreia   │   │ Lint/Test  │   │ Doc+Commit│
│ Checa débito│  │ 6 elems  │   │ trava/OK   │   │ Segue plano│   │ Verifica   │   │ Versão    │
└────────────┘   └──────────┘   └────────────┘   └────────────┘   └────────────┘   └───────────┘
```

---

## Estágio 1 — PRE-AUDIT (carregar contexto, checar débito)

- Carregue `sdd_summary/00_index.md`, depois só o doc de domínio relevante.
- Passe os olhos em `sdd_summary/40_further_tasks.md` e `lessons_learned.md` para débitos/peculiaridades relacionadas.
- Confirme que o estado atual bate com o esperado. Se não → pare e reporte.
- **Saída:** uma declaração clara do estado atual e do objetivo.

## Estágio 2 — SPEC (desenho)

- Produza a spec de 6 elementos (veja a skill `spec-first`): Outcomes, Scope, Constraints,
  Decisions, Tasks, Verification.
- Para trabalho grande/ambíguo, rode primeiro a **Fase de Clarificação**
  (`sdd_summary/00_how_to_plan.md`).
- Escreva em `plans/active/<feature>.md` com status `DRAFT`.
- Aplique o teste **"IA Mais Burra"** antes de prosseguir.

## Estágio 3 — APPROVAL (parada obrigatória 🔒)

- Apresente o plano. **Aguarde o humano marcá-lo como `APPROVED`.**
- **Não** escreva código de produção antes da aprovação.
- Uma vez aprovado → a execução autônoma é autorizada (Estágio 4 em diante, sem perguntar a cada passo).

## Estágio 4 — IMPLEMENT (rastrear tarefas, seguir regras)

- Execute as tarefas do plano em ordem; marque-as conforme avança (status → `IN_PROGRESS`).
- Siga `CODING_PHILOSOPHY.md` (4 camadas) e `code-standards`.
- Aplique **Refactor-or-Register** para débito adjacente (≤3 arquivos conserte agora, senão registre).
- Se a realidade contradiz o plano → **PARE e reporte.** Nunca improvise.

## Estágio 5 — POST-AUDIT (verificar)

- Rode lint, typecheck, testes e build (conforme `AGENTS.md` §13 Comandos).
- Reporte a saída **real**. Se algo falhar → conserte ou pare; nunca alegue verde quando está vermelho.

## Estágio 6 — GATE (documentar, commitar, versionar)

1. **Checagem de docs** — emita `📄 sdd_summary/ desatualizado?` e atualize os docs se necessário.
2. **CHANGELOG** — acrescente uma entrada com o bump de SemVer correto.
3. **Commit** — um conventional commit por mudança lógica.
4. Mova o plano de `plans/active/ → plans/done/` e defina status `DONE`.
5. **Deploy** — peça aprovação humana. Nunca faça deploy de forma autônoma.

---

## Escalando por token_mode

- **economy** — rode o gate completo mas mantenha cada estágio enxuto; spec só para trabalho multi-camada.
- **balanced** — gate completo; spec para > 3 arquivos.
- **full** — gate completo; spec para tudo não-trivial, com alternativas documentadas.
