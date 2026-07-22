---
name: ai-spec-writing
description: Optional skill for projects that build AI/LLM features. Guides prompt architecture, tool/function design, evals, and guardrails. Use only when the project ships AI-powered functionality.
---

# Skill: AI Spec Writing (opcional)

> Carregue isto **somente** para projetos que constroem features com IA/LLM. Adiciona
> disciplina de arquitetura de prompt e de agente por cima da spec normal.

## Quando se aplica
O projeto entrega: um chatbot/assistente, RAG, um agente/tool-runner, um LLM-as-judge,
geração de conteúdo, classificação/extração sobre linguagem natural, ou similar.

## Seções extras de spec (adicionar à spec de 6 elementos)

1. **Definição da tarefa** — o trabalho exato que o modelo faz, com 2–3 exemplos de entrada→saída.
2. **Arquitetura de prompt** — papéis system vs. user; onde instruções, contexto e dados vão.
   Mantenha as instruções estáveis e cacheáveis; coloque dados voláteis por último.
3. **Tools / functions** — para cada uma: nome, propósito, schema de input tipado, formato de
   saída, modo de falha.
4. **Estratégia de contexto** — o que é recuperado/carregado, a ordem, e o orçamento de tokens.
5. **Guardrails** — condições de recusa, validação de input/output, tratamento de PII, defesa
   contra injection.
6. **Avaliação** — um conjunto pequeno de avaliação com saídas esperadas; como regressões são
   detectadas.

## Princípios
- **Andaime determinístico, núcleo probabilístico.** Valide/parseie a saída do modelo; nunca
  confie nela crua.
- **Falhe fechado.** Em baixa confiança ou saída inválida, degrade com segurança — não adivinhe.
- **Versione prompts** como código; registre mudanças em `lessons_learned.md`.
- **Meça antes de ajustar.** Nenhuma mudança de prompt sem uma avaliação que prove que ajudou.

## Notas sobre provedores
IDs de modelo, preços, limites de contexto e caching diferem por provedor — confirme na
documentação atual do provedor em vez de confiar na memória antes de se comprometer com um
modelo ou orçamento.
