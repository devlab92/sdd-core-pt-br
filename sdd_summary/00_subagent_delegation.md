# 00_subagent_delegation.md — Delegação a Sub-Agentes & Higiene de Contexto

> A delegação mantém o contexto do agente principal limpo. Pesquisa, varredura e auditoria
> são pesadas em tokens e de baixa criatividade — perfeitas para sub-agentes leves. A
> implementação fica no agente principal, que detém acesso de escrita e contexto completo.

Aplica-se apenas quando `subagent_enabled: true` em [`sdd.config.md`](../sdd.config.md).

---

## Matriz de delegação

| Tipo de tarefa | Tier de modelo sugerido | Justificativa |
|-----------|----------------------|-----------|
| Busca rápida de arquivo | mais leve / `flash_lite` | Tokens mínimos, rápido |
| Pesquisa na base de código (multi-arquivo) | leve / `flash` | Contexto moderado, isolado |
| Auditoria de segurança | leve / `flash` | Guiada por checklist, isolada |
| Planejamento de arquitetura complexo | forte / `pro` / inherit | Precisa de raciocínio completo |
| Implementação de código | **agente principal** | Precisa de ferramentas de escrita + contexto completo |
| Atualizações de docs pós-tarefa | leve / `flash` | Formulaico, baixa criatividade |

> Mapeie os tiers para o que seu provedor oferecer (sub-agentes do Claude, flash/pro do
> Gemini, modelos locais pequenos/grandes).

---

## Intensidade de delegação por `token_mode`

- **economy** — delegue agressivamente; mantenha o agente principal quase só para escritas.
- **balanced** — delegue pesquisa + auditoria; planeje e implemente no principal.
- **full** — delegue só pesquisa pesada; o modelo forte faz a maior parte do raciocínio.

---

## Higiene de Contexto — a "Zona Inteligente"

A qualidade do LLM degrada após ~60–80% da capacidade de contexto ("Lost in the Middle").
Defenda a zona:

1. **Carregamento sob demanda** — carregue [`00_index.md`](00_index.md) primeiro, depois só
   o doc relevante.
2. **Saída enxuta** — sem enchimento, sem recolar código, sem narrativa de processo.
3. **Compactar após tarefas longas** — resuma o que importa, descarte o resto.
4. **Delegue leituras pesadas** — um sub-agente retorna uma conclusão, não 2.000 linhas de
   arquivos.

---

## Como é uma boa delegação

- **Dê ao sub-agente uma pergunta estreita e fechada** ("Quais arquivos importam
  `authService`? Retorne uma lista arquivo:linha.") — não uma tarefa aberta.
- **Peça a conclusão, não o material bruto.** O sub-agente lê; o agente principal decide.
- **Nunca delegue escritas** que precisem de contexto completo do projeto.
