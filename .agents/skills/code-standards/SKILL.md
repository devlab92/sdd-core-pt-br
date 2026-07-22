---
name: code-standards
description: Stack-agnostic code standards plus the Refactor-or-Register rule for handling adjacent tech debt. Use during implementation (Stage 4) whenever writing or touching code.
---

# Skill: Code Standards

> Padrões universais que se aplicam a qualquer stack. Regras específicas de stack são
> anexadas pelo `BOOTSTRAP_PROMPT.md` sob `AGENTS.md` §6.

## Nomenclatura
- `camelCase` — funções, variáveis.
- `PascalCase` — tipos, classes, componentes.
- `snake_case` — nomes de arquivo.
- Nomes descritivos em vez de comentários. Nomes devem carregar intenção.

## Estrutura (das Camadas 2–3 do CODING_PHILOSOPHY)
- Single Responsibility por unidade. Early returns em vez de aninhamento profundo.
- Funções puras quando possível. DRY, mas sem abstração prematura.
- Separação em camadas: rota → controller → service → repository.
- Valide input nas fronteiras. Erros tipados nas fronteiras.
- Centralize a config; sem literais mágicos espalhados.

## Frontend (quando `design_system: true`)
- **Biblioteca de componentes primeiro, código inline nunca** (Camada 3).
- `id` semântico + classe BEM em todo elemento interativo.
- Só tokens de design semânticos — sem cores/espaçamentos hard-coded.

## A Regra Refactor-or-Register

Ao encontrar código não-padrão / legado / com débito adjacente à sua tarefa:

| Condição | Ação |
|-----------|--------|
| Impacto **≤ 3 arquivos** E mudança é direta | **Refatore AGORA** (parte desta tarefa) |
| Impacto **> 3 arquivos** OU mudança é complexa | **Registre** em `sdd_summary/40_further_tasks.md` |

Uma entrada de registro deve incluir: **prioridade** (P1/P2/P3) + **arquivos afetados** + **data**.

> Nunca expanda o escopo de uma tarefa silenciosamente. Ou conserte de forma limpa agora, ou
> registre e siga em frente.

## Higiene
- Sem código morto, sem blocos comentados, sem `console.log`/prints de debug deixados para trás.
- Sem duplicação de código de algo que já existe — referencie e reutilize.
