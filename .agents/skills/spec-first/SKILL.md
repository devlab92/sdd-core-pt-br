---
name: spec-first
description: Enforces writing a 6-element specification before implementation — Outcomes, Scope, Constraints, Decisions, Tasks, Verification. Use in Stage 2 of the quality gate, for any change that needs a plan.
---

# Skill: Spec-First

> Nenhum código de produção sem uma spec. Uma spec é o contrato que torna a execução
> autônoma segura. Este é o Estágio 2 do `quality-gate`.

## Os 6 elementos

Toda spec (plano) contém exatamente estes, em ordem:

1. **Outcomes** — como é o "pronto", em termos observáveis/testáveis.
2. **Scope** — o que está **dentro**, e explicitamente o que está **fora**.
3. **Constraints** — tecnologia, compatibilidade, tempo, inegociáveis.
4. **Decisions** — escolhas feitas + alternativas rejeitadas + *o porquê* (conforme
   `CODING_PHILOSOPHY.md` Camada 4).
5. **Tasks** — passos ordenados e atômicos. Marque cada arquivo `[CREATE]` / `[MODIFY]` / `[DELETE]`.
6. **Verification** — automatizada (comandos exatos + saída esperada) e checagens manuais.

Use o template em `plans/_TEMPLATE.plan.md`.

## O teste da "IA Mais Burra" (deve passar antes da Approval)

> Uma IA que nunca viu este projeto conseguiria executar esta spec sem perguntar nada?

- ✅ Comandos exatos com caminhos absolutos.
- ✅ Nomes exatos: arquivos, branches, env vars, segredos.
- ✅ Saída esperada para cada passo de verificação.
- ✅ Tratamento de falha para cada passo arriscado.
- ❌ Nada de "ajuste conforme necessário" / "verifique se está ok".

## Disciplina de tokens em specs

- `[MODIFY]` → descreva as mudanças cirurgicamente; nunca cole arquivos inteiros.
- `[CREATE]` → conteúdo completo é aceitável.
- Referencie código existente como `arquivo:linha`. Tabelas em vez de prosa. 1 spec = 1 objetivo.

## Clarificação primeiro (features grandes/ambíguas)

Se existir mais de uma abordagem razoável, ou se um humano deveria decidir um trade-off,
escreva `plans/active/<feature>.clarification.md` e resolva as perguntas **antes** da spec.
