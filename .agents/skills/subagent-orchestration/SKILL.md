---
name: subagent-orchestration
description: How to spawn and manage lightweight sub-agents for research, scanning, and audits to preserve main-agent context. Use when a task needs heavy reading you don't want polluting main context.
---

# Skill: Sub-Agent Orchestration

> Companheiro operacional de `sdd_summary/00_subagent_delegation.md`.
> Aplica-se apenas quando `subagent_enabled: true` em `sdd.config.md`.

## Quando delegar
Delegue trabalho que é **pesado em tokens e de baixa criatividade**, e onde você só precisa
da conclusão:
- Pesquisa multi-arquivo na base de código ("onde X é usado?").
- Auditorias de segurança/qualidade guiadas por checklist.
- Atualizações formulaicas de docs pós-tarefa.

Mantenha no **agente principal**: qualquer coisa que precise de acesso de escrita + contexto
completo do projeto (ou seja, implementação).

## Tiers de modelo

| Tarefa | Tier |
|------|------|
| Busca rápida de arquivo | mais leve |
| Pesquisa multi-arquivo | leve |
| Auditoria de segurança | leve |
| Planejamento de arquitetura | forte / inherit |
| Implementação | agente principal |
| Atualizações de docs | leve |

## Como escrever um bom briefing de sub-agente
1. **Uma pergunta fechada.** "Liste todo arquivo que importa `authService`, como `arquivo:linha`."
   — não "dê uma olhada em auth."
2. **Especifique o formato de retorno.** Uma lista, um sim/não + evidência, um checklist preenchido.
   Não despejos brutos de arquivos.
3. **Somente leitura, salvo indicação contrária.** Sub-agentes pesquisam; o agente principal
   decide e escreve.
4. **Escopo limitado.** Nomeie os diretórios/globs a pesquisar para não vagar.

## Anti-padrões
- ❌ Delegar uma tarefa aberta ("melhore o código").
- ❌ Pedir a um sub-agente para tomar decisões de produto/design.
- ❌ Deixar um sub-agente retornar 2.000 linhas que você depois cola no contexto principal.
