---
# ─────────────────────────────────────────────────────────────
# Configuração do SDD-Core
# A IA lê este arquivo no início da sessão. Sem dependências — edite manualmente.
# ─────────────────────────────────────────────────────────────
token_mode: balanced          # economy | balanced | full
ai_provider: cloud            # cloud | local | hybrid
local_model_context: 8000     # tamanho da janela de contexto em tokens (se local/híbrido)
auto_changelog: true          # a IA acrescenta ao CHANGELOG.md após commits
auto_doc_update: true         # a IA roda a forcing function "sdd_summary/ desatualizado?"
design_system: true           # false para projetos apenas back-end (pula o DESIGN.md)
subagent_enabled: true        # false se o provedor de IA não suportar sub-agentes
language: pt-BR                # idioma da conversa / UI
doc_language: pt-BR            # idioma dos arquivos de documentação
---

# Como este arquivo funciona

Os valores acima ajustam a **Matriz de Comportamento** em [`AGENTS.md`](AGENTS.md#1-matriz-de-comportamento).
Altere-os para se adequar ao projeto e à IA em uso.

## `token_mode`
- **`economy`** 🟢 — Modelos locais/baratos ou orçamento apertado. Saída enxuta, delegação
  agressiva a sub-agentes, docs mínimas, plans só para mudanças multi-camada.
- **`balanced`** 🟡 — O padrão sensato. Templates completos, delegação moderada, plans para
  > 3 arquivos.
- **`full`** 🔴 — Modelos de ponta, qualidade acima de custo. Docs extensas, múltiplas
  alternativas de pesquisa, plans para tudo não-trivial.

## `ai_provider`
- **`cloud`** — Claude / Gemini / GPT com contexto grande.
- **`local`** — Ollama / LM Studio / etc. Combine com um `local_model_context` realista.
- **`hybrid`** — Cloud para planejamento, local para edições em massa (ou vice-versa).

## Feature toggles
Defina como `false` para desabilitar um subsistema que o projeto não precisa (ex.:
`design_system: false` para um serviço puramente API, `subagent_enabled: false` para uma IA
sem suporte a sub-agentes).

> **Por que isso importa:** um modelo local de 8K em modo `economy` se comporta de forma
> fundamentalmente diferente de um modelo de ponta em modo `full` — e ambos produzem bons
> resultados *dentro de suas restrições*.
