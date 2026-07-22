# 00_index.md — Índice Mestre da Documentação

> **Carregue este arquivo primeiro, sempre.** É o mapa da base de conhecimento do projeto.
> Depois carregue **somente** o doc de domínio específico que você precisa. Nunca varra
> todos os docs às cegas — é a forma mais rápida de queimar contexto (veja Economia de
> Tokens em `AGENTS.md`).

---

## Como usar este índice

1. Identifique o domínio que sua tarefa toca (nas tabelas abaixo).
2. Carregue **somente** aquele doc.
3. Se não existir doc para o domínio, isso é um sinal: crie um após a tarefa
   (veja [`00_skill_documenting.md`](00_skill_documenting.md)).

---

## Docs de protocolo & meta (sempre relevantes)

| Doc | Propósito |
|-----|---------|
| [`00_how_to_plan.md`](00_how_to_plan.md) | Como escrever plans, a fase de clarificação, o teste "IA mais burra", execução autônoma |
| [`00_skill_documenting.md`](00_skill_documenting.md) | Como escrever e manter docs de feature |
| [`00_subagent_delegation.md`](00_subagent_delegation.md) | Quando e como delegar a sub-agentes; higiene de contexto |
| [`00_workflow_guide.md`](00_workflow_guide.md) | A arquitetura de 3 camadas: Intelligence → Skills → Design System |

---

## Memória viva

| Doc | Propósito |
|-----|---------|
| [`lessons_learned.md`](lessons_learned.md) | Padrões, anti-padrões e peculiaridades do projeto aprendidos entre sessões |
| [`31_version_history.md`](31_version_history.md) | Histórico de SemVer + regras de conventional commits |
| [`40_further_tasks.md`](40_further_tasks.md) | Registro de débito técnico (saídas do Refactor-or-Register) |
| [`23_infra_troubleshooting.md`](23_infra_troubleshooting.md) | Log de incidentes (Sintoma → Causa → Solução → Prevenção) |
| [`44_frontend_checklist.md`](44_frontend_checklist.md) | Checklist de UI antes da entrega |

---

## Docs de feature / domínio

> _Populado pelo `BOOTSTRAP_PROMPT.md` e ampliado conforme o projeto evolui._
> Uma linha por feature ou módulo. Mantenha em ordem alfabética.

| Doc | Módulo / Feature | Arquivos-chave |
|-----|------------------|-----------|
| `<exemplo>_auth.md` | Autenticação | `src/auth/*` |
| _…_ | _…_ | _…_ |

---

## Convenção de nomes

- `00_*` — protocolo / meta (carregado com frequência).
- `2x_*` — operações / infra.
- `3x_*` — histórico / versionamento.
- `4x_*` — tarefas / checklists.
- `<nome>.md` — uma feature ou módulo específico.
