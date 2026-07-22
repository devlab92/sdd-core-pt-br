<div align="center">

# 🧭 sdd-core

**Um sistema operacional plug-and-play para desenvolvimento assistido por IA.**

Spec-Driven Development · Orquestração de Agentes · Memória Auto-Aprendiz · Economia de Tokens

_Agnóstico de stack · Agnóstico de provedor · Uma colada para ativar_

![status](https://img.shields.io/badge/status-active-brightgreen)
![license](https://img.shields.io/badge/license-MIT-blue)
![AI](https://img.shields.io/badge/AI-Claude%20%7C%20Gemini%20%7C%20Cursor%20%7C%20Copilot-8A2BE2)
![docs](https://img.shields.io/badge/docs-first-orange)

</div>

---

## O que é isto?

`sdd-core` é um pequeno conjunto de arquivos Markdown que você coloca na raiz de **qualquer**
projeto. A partir desse momento, **todo agente de IA** que toca o repositório — Claude,
Gemini, Cursor, Copilot ou um modelo local — lê as mesmas regras e é obrigado a seguir a
**mesma ordem de pensamento** e o **mesmo pipeline de qualidade**, sempre.

Não é uma biblioteca e não tem runtime. É a **cultura e os guardrails** que transformam uma
IA de um gerador de código improvisador em um engenheiro disciplinado.

## O problema que resolve

Codar com IA falha de três formas previsíveis. O sdd-core instala um mecanismo contra cada uma:

| Falha crônica | O mecanismo que a impede |
|-----------------|-----------------------------|
| 🧩 **IA improvisa** decisões que um humano deveria tomar | **Fase de Clarificação** + uma parada obrigatória de **Approval** antes de qualquer código |
| 📉 **Documentação apodrece** em semanas | **Forcing function** após toda tarefa: `📄 sdd_summary/ desatualizado?` |
| 🕳️ **Dívida técnica cresce invisível** | Regra **Refactor-or-Register** com um limite rígido (≤3 arquivos conserte agora, senão registre) |

## Os dois motores

### 1. O Modelo de Pensamento de 4 Camadas — *o que pensar, em ordem*
Todo agente pensa nesta sequência antes de escrever código (nunca pulando, nunca começando na 4):

```
1. THINK FIRST   →   2. STRUCTURE   →   3. SCALE   →   4. RESEARCH
   problema &           SRP, funções       IDs, componentes  padrão primeiro;
   edge cases           puras,             primeiro,         alternativas só
   solução mais         early returns      separação em      se justificado
   simples                                 camadas
```
→ [`CODING_PHILOSOPHY.md`](CODING_PHILOSOPHY.md)

### 2. O Quality Gate de 6 Estágios — *como executar, com segurança*
Toda mudança não-trivial flui por este pipeline. **Approval** e **Deploy** são as únicas duas
paradas obrigatórias; tudo entre elas roda de forma autônoma.

```
1 PRE-AUDIT → 2 SPEC → 3 APPROVAL 🔒 → 4 IMPLEMENT → 5 POST-AUDIT → 6 GATE
carrega ctx    desenha   humano trava    rastreia tasks  lint/test      doc + CHANGELOG
checa débito   6 elems   o plano         segue regras    verifica build  + commit + versão
```
→ [`.agents/skills/quality-gate/SKILL.md`](.agents/skills/quality-gate/SKILL.md)

---

## Início rápido

```bash
# 1. Traga os arquivos para a raiz do seu projeto (novo ou existente)
#    Opção A — como template: clique em "Use this template" no GitHub
#    Opção B — copie os arquivos manualmente
#    Opção C — degit (sem histórico git):
npx degit devlab92/sdd-core-ptbr ./meu-projeto

# 2. Abra sua sessão de IA para código (Claude Code / Cursor / Gemini / ...)

# 3. Cole o conteúdo de BOOTSTRAP_PROMPT.md como sua primeira mensagem
```

A IA então:
1. lê o framework, 2. detecta sua stack, 3. te entrevista, 4. mostra um plano de setup para
**sua aprovação**, 5. customiza tudo, 6. cria os docs iniciais e o primeiro commit.

→ [`BOOTSTRAP_PROMPT.md`](BOOTSTRAP_PROMPT.md)

---

## Como é organizado — 3 camadas

```
INTELLIGENCE  (o cérebro)   AGENTS.md · CODING_PHILOSOPHY.md · sdd.config.md · sdd_summary/
     ↓
SKILLS        (as mãos)     .agents/skills/* · plans/
     ↓
DESIGN SYSTEM (o rosto)     DESIGN.md.template · 44_frontend_checklist.md   (só frontend)
```
→ [`sdd_summary/00_workflow_guide.md`](sdd_summary/00_workflow_guide.md)

## Mapa de arquivos

```
sdd-core/
├── README.md                    ← você está aqui
├── AGENTS.md                    ← regras canônicas (fonte única de verdade)
├── CLAUDE.md · GEMINI.md · .cursorrules   ← espelhos finos → AGENTS.md
├── CODING_PHILOSOPHY.md         ← o modelo de pensamento de 4 camadas
├── sdd.config.md                ← modo de operação (economy | balanced | full)
├── BOOTSTRAP_PROMPT.md          ← o prompt de ativação em uma colada
├── CHANGELOG.md                 ← memória viva mantida pela IA (Keep a Changelog)
├── DESIGN.md.template           ← esqueleto universal de design system
│
├── sdd_summary/                 ← base de conhecimento viva + memória
│   ├── 00_index.md              ← carregue isto primeiro, sempre
│   ├── 00_how_to_plan.md        ← planejamento, clarificação, teste "IA mais burra", autonomia
│   ├── 00_skill_documenting.md  ← como manter os docs vivos
│   ├── 00_subagent_delegation.md← delegação + higiene de contexto
│   ├── 00_workflow_guide.md     ← a arquitetura de 3 camadas
│   ├── lessons_learned.md       ← auto-aprendizado entre sessões
│   ├── 23_infra_troubleshooting.md · 31_version_history.md
│   ├── 40_further_tasks.md      ← registro de débito técnico
│   └── 44_frontend_checklist.md
│
├── plans/                       ← contratos de execução
│   ├── active/ · done/          ← DRAFT → APPROVED → IN_PROGRESS → DONE
│   └── _TEMPLATE.plan.md · _TEMPLATE.clarification.md
│
├── .agents/skills/              ← as 7 skills
│   ├── quality-gate/ · spec-first/ · code-standards/ · security-check/
│   ├── subagent-orchestration/ · handoff/ · ai-spec-writing/ (opcional)
│
├── .github/                     ← CI, release, templates de issue/PR, CODEOWNERS, dependabot
│   └── workflows/ci.yml · release.yml
│
├── .cursor/rules/               ← regras do Cursor com escopo por arquivo (economia de tokens)
├── .editorconfig · .gitignore · .env.example
├── CONTRIBUTING.md · SECURITY.md · LICENSE
```

---

## Configuração — um arquivo, três modos

[`sdd.config.md`](sdd.config.md) ajusta como a IA se comporta. Um modelo local de 8K em modo
`economy` e o Claude em modo `full` produzem bons resultados **dentro de suas restrições**.

| Comportamento | Economy 🟢 | Balanced 🟡 | Full 🔴 |
|----------|-----------|------------|--------|
| Pesquisar alternativas | Pular | 1 | 3+ |
| Documentação | Mínima | Padrão | Extensa |
| Sub-agentes | Agressivo | Moderado | Mínimo |
| Plans exigidos | Só multi-camada | > 3 arquivos | Tudo não-trivial |
| Respostas | Enxutas | Balanceadas | Detalhadas |

## Interoperabilidade multi-IA

`AGENTS.md` é a **fonte única de verdade**. `CLAUDE.md`, `GEMINI.md` e `.cursorrules` são
espelhos finos que apontam para ele — então trocar ou misturar ferramentas de IA nunca muda
as regras.

## Versionamento

Híbrido por design: a IA mantém [`CHANGELOG.md`](CHANGELOG.md) localmente após todo commit
(memória legível), e o GitHub Actions publica releases oficiais. Use o GitHub ou não — o
CHANGELOG é sempre a fonte de verdade.

`fix:`/`chore:` → **patch** · `feat:` → **minor** · `BREAKING CHANGE`/`!` → **major**

---

## Perguntas frequentes

**Preciso do GitHub?** Não. Tudo funciona localmente; o GitHub Actions é um bônus opcional.

**Isso me prende a uma única IA?** Não. Foi desenhado para o oposto — consistência *entre* IAs.

**~40 arquivos não é demais?** O bootstrap cria só o que seu projeto precisa. Um serviço
apenas back-end pula o design system; um provedor sem sub-agentes desabilita esse caminho.

**Posso usar em um projeto existente?** Sim — o bootstrap escaneia o código existente e o documenta.

## Contribuindo

O sdd-core segue seu próprio processo. Veja [`CONTRIBUTING.md`](CONTRIBUTING.md). Relatos de
segurança: [`SECURITY.md`](SECURITY.md).

## Licença

[MIT](LICENSE) © 2026 Luiz Augusto Barbieri
