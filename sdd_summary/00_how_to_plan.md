# 00_how_to_plan.md — O Protocolo de Planejamento

> Como todo plano em `plans/active/` é escrito, revisado, aprovado e executado.
> Um plano é um contrato entre o humano e a IA. É o que torna a execução autônoma segura.

---

## O ciclo de vida do plano (máquina de estados)

```
DRAFT ──▶ APPROVED ──▶ IN_PROGRESS ──▶ DONE
  │                                       │
  └──────────────▶ ABANDONED ◀────────────┘
```

- **DRAFT** — sendo escrito / em revisão. Nenhum código de produção ainda.
- **APPROVED** — o humano travou o plano. A execução autônoma pode começar.
- **IN_PROGRESS** — execução em andamento; tarefas marcadas conforme concluídas.
- **DONE** — verificado como completo. Mova o arquivo de `plans/active/` para `plans/done/`.
- **ABANDONED** — abandonado. Mova para `plans/done/` com uma justificativa de uma linha.

O status é um campo no topo do arquivo do plano.

---

## Passo 0 — A Fase de Clarificação (para features grandes / ambíguas)

**Antes** de escrever um plano para algo complexo ou pouco especificado, escreva um arquivo
de clarificação:

```
plans/active/<feature>.clarification.md
```

- Liste as **perguntas em aberto** — qualquer coisa em que um *humano* deveria decidir
  (comportamento de produto, trade-offs, prioridades, restrições externas).
- Pergunte, obtenha respostas, itere. **Não** escreva o plano até as perguntas serem resolvidas.
- Isso previne o modo de falha #1: **uma IA tomando decisões de design que o humano deveria tomar.**

> Se uma feature toca > 3 arquivos, tem implicações de UX, ou tem mais de uma abordagem
> razoável → precisa de uma fase de clarificação primeiro.

---

## Anatomia de um plano (os 6 elementos)

Todo plano (veja [`_TEMPLATE.plan.md`](../plans/_TEMPLATE.plan.md)) contém:

1. **Outcomes** — como é o "pronto", em termos observáveis.
2. **Scope** — o que está dentro, e explicitamente o que está **fora**.
3. **Constraints** — tecnologia, tempo, compatibilidade, inegociáveis.
4. **Decisions** — as escolhas de design feitas (e alternativas rejeitadas + o porquê).
5. **Tasks** — passos ordenados e atômicos. Cada arquivo marcado `[CREATE]` / `[MODIFY]` / `[DELETE]`.
6. **Verification** — automatizada (comandos + saída esperada) e checagens manuais.

---

## A Regra de Ouro — o Teste da "IA Mais Burra"

> **Uma IA que nunca viu este projeto conseguiria executar este plano sem perguntar nada?**

Se não, o plano não está pronto. Checklist:

- ✅ Comandos exatos, com caminhos absolutos.
- ✅ Nomes exatos: segredos, arquivos, branches, env vars.
- ✅ Saída esperada para cada passo de verificação.
- ✅ O que fazer em caso de falha em cada passo arriscado.
- ❌ Nunca "ajuste conforme necessário", "verifique se está ok", "trate apropriadamente".

---

## Execução Autônoma (Regra 7)

Uma vez que um plano está **APPROVED**:

- Execute **todas** as fases de ponta a ponta, sem parar para pedir permissão entre os passos.
- A **única** parada obrigatória é o **deploy**.
- Se **a realidade contradiz o plano** — um arquivo não está onde esperado, um comando falha,
  uma premissa se mostra falsa — **PARE imediatamente e reporte.** Nunca improvise uma solução
  alternativa nem expanda o escopo silenciosamente.

Isso é o que torna a autonomia segura: o plano é a fronteira, e desvios aparecem em voz alta.

---

## Economia de Tokens em plans

- **1 plano = 1 objetivo.** Descobertas paralelas → [`40_further_tasks.md`](40_further_tasks.md).
- Para arquivos `[MODIFY]`, descreva as mudanças **cirurgicamente** — nunca cole o arquivo inteiro.
- Só cole conteúdo completo para arquivos `[CREATE]`.
- Referencie código existente como `caminho/do/arquivo.ts:42`, nunca o recole.
- Tabelas > prosa. Sem narrativa de processo.
