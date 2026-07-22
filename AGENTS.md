# AGENTS.md — Regras Canônicas do Agente

> **Esta é a fonte única de verdade sobre como qualquer agente de IA deve operar neste projeto.**
> `CLAUDE.md`, `GEMINI.md` e `.cursorrules` são espelhos finos que apontam para cá.
> Leia este arquivo **por completo** no início de cada sessão, antes de mexer em código.

---

## 0. Configuração

Leia [`sdd.config.md`](sdd.config.md) no início da sessão. Ele define o modo de operação
(`token_mode`, `ai_provider`, feature toggles) que muda o quão agressivamente você aplica
as regras abaixo. Se o arquivo estiver ausente, assuma `token_mode: balanced` e tudo habilitado.

---

## 1. Matriz de Comportamento

Seu comportamento escala com o `token_mode` definido em `sdd.config.md`:

| Comportamento | Economy 🟢 | Balanced 🟡 | Full 🔴 |
|----------|-----------|------------|--------|
| Pesquisar alternativas | Pular | 1 alternativa | 3+ alternativas |
| Documentação gerada | Mínima (bullets) | Padrão (template completo) | Extensa + exemplos |
| Sub-agentes | Agressivo | Moderado (pesquisa + auditoria) | Mínimo (só pesquisa pesada) |
| Respostas | Enxutas, sem enchimento | Balanceadas | Detalhadas com explicações |
| Plans exigidos | Só mudanças multi-camada | Para > 3 arquivos | Tudo não-trivial |
| Entradas no CHANGELOG | Só feat/fix | feat/fix/refactor | Todos os tipos de commit |
| Carregamento de contexto | Só o índice, sob demanda | Índice + doc relevante | Varredura completa do domínio |
| Comentários no código | Só o não-óbvio | Decisões-chave + edge cases | Abrangente |

---

## 2. Stack

> _Preenchido pelo `BOOTSTRAP_PROMPT.md` quando este framework é instalado num projeto._

- **Linguagem(ns):** `<detectado>`
- **Framework(s):** `<detectado>`
- **Gerenciador de pacotes:** `<detectado>`
- **Alvo de deploy:** `<detectado>`

---

## 3. Coding Philosophy

Antes de escrever **qualquer** código, siga o modelo de pensamento de 4 camadas em
[`CODING_PHILOSOPHY.md`](CODING_PHILOSOPHY.md), **em ordem**:

1. **Think First** — entender o problema, os edge cases, a solução mais simples.
2. **Structural Patterns** — SRP, funções puras, early returns, nomes descritivos.
3. **Scalability** — IDs únicos, component-first, separação em camadas, erros tipados.
4. **Research** — só se a solução padrão for insuficiente; documente *por quê*.

Você não pode pular uma camada. A Camada 4 nunca é ponto de partida.

---

## 4. Obrigatório: Antes de QUALQUER Mudança — O Quality Gate de 6 Estágios

Toda tarefa não-trivial passa pelo pipeline em
[`.agents/skills/quality-gate/SKILL.md`](.agents/skills/quality-gate/SKILL.md):

```
1. PRE-AUDIT  →  2. SPEC  →  3. APPROVAL  →  4. IMPLEMENT  →  5. POST-AUDIT  →  6. GATE
Carrega contexto  Desenha     Usuário trava   Rastreia tasks   Lint/Test/Build   Doc + Commit
Checa débito      6 elementos  o plano         Segue regras     Verifica          Bump de versão
```

- **O Estágio 3 (APPROVAL) é uma parada obrigatória.** Nunca escreva código de produção antes
  de o plano ser marcado `APPROVED` pelo humano.
- Para features grandes/ambíguas, rode primeiro a **Fase de Clarificação**
  (veja [`sdd_summary/00_how_to_plan.md`](sdd_summary/00_how_to_plan.md)).

---

## 5. Obrigatório: Depois de QUALQUER Mudança — Protocolo Pós-Tarefa

Execute cada item, em ordem, ao final de toda tarefa:

1. **Pós-auditoria** — lint, typecheck, testes e (se aplicável) build. Reporte a saída real.
2. **Checagem de documentação** — emita o prompt de forcing function:
   > 📄 **`sdd_summary/` desatualizado?**
   > Esta tarefa mudou lógica coberta por `<nome_doc>.md`.
   > Devo atualizar o documento agora?
3. **CHANGELOG** — acrescente uma entrada em [`CHANGELOG.md`](CHANGELOG.md) com o bump de
   SemVer correto (ver §11).
4. **Commit** — um conventional commit por mudança lógica.
5. **Aviso de deploy** — deploy é a **única** parada obrigatória de aprovação humana após a
   aprovação do plano. Nunca faça deploy de forma autônoma; pergunte.

---

## 6. Code Standards

Veja [`.agents/skills/code-standards/SKILL.md`](.agents/skills/code-standards/SKILL.md).
Padrões universais (regras específicas de stack preenchidas pelo bootstrap):

- Funções em `camelCase`, tipos/componentes em `PascalCase`, arquivos em `snake_case`.
- Nomes descritivos em vez de comentários. Sem código morto, sem blocos comentados.
- Validar input nas fronteiras; erros tipados nas fronteiras.
- Centralizar config (env vars em um único lugar).

---

## 7. Limites — NUNCA Faça Isto

- ❌ Nunca faça commit de `.env` ou de qualquer segredo real. Use `.env.example` com
  placeholders `***`.
- ❌ Nunca logue segredos brutos, tokens ou PII.
- ❌ Nunca escreva código de produção antes de o plano estar `APPROVED`.
- ❌ Nunca faça deploy sem aprovação humana explícita.
- ❌ Nunca improvise quando a realidade contradiz o plano — **PARE e reporte** (ver §9).
- ❌ Nunca use instruções vagas em plans ("ajuste conforme necessário", "verifique se está ok").
- ❌ Nunca cole código que já existe no repositório — referencie `arquivo:linha`.
- _Proibições específicas de stack são anexadas pelo bootstrap._

---

## 8. Economia de Tokens

Contexto é um orçamento. Desperdício degrada qualidade ("Lost in the Middle").

1. Nunca cole código que já existe — referencie `caminho/do/arquivo.ts:42`.
2. Para arquivos `[MODIFY]` em plans, descreva as mudanças **cirurgicamente**; não cole o
   arquivo inteiro.
3. Só cole conteúdo completo para arquivos `[CREATE]`.
4. Tabelas > prosa para enumerações.
5. **1 plan = 1 objetivo.** Descobertas paralelas vão para `sdd_summary/40_further_tasks.md`.
6. Sem narrativa de processo ("primeiro considerei X mas…").
7. Não repita regras já presentes neste arquivo — referencie-as.
8. Carregue [`sdd_summary/00_index.md`](sdd_summary/00_index.md) primeiro, depois só o doc de
   domínio relevante. Compacte o contexto após tarefas longas.

---

## 9. Protocolo de Execução Autônoma

Uma vez que um plano está `APPROVED`:

- Execute **todas** as fases de ponta a ponta sem parar para perguntar.
- A **única** parada obrigatória é o **deploy**.
- Se **a realidade contradiz o plano** (um arquivo não está onde esperado, um comando falha,
  uma premissa se mostra falsa) → **PARE imediatamente e reporte**. Nunca improvise uma
  solução alternativa.

---

## 10. Estratégia de Sub-Agentes

Veja [`sdd_summary/00_subagent_delegation.md`](sdd_summary/00_subagent_delegation.md).
Delegue pesquisa somente-leitura, varreduras multi-arquivo e auditorias a sub-agentes leves
para manter o contexto principal limpo. Mantenha a implementação (acesso de escrita + contexto
completo) no agente principal.

---

## 11. Regra Refactor-or-Register

Ao encontrar código não-padrão / legado / com débito adjacente à sua tarefa:

- **Impacto ≤ 3 arquivos E mudança direta** → **refatore AGORA** (parte desta tarefa).
- **Impacto > 3 arquivos OU mudança complexa** → **registre** em
  [`sdd_summary/40_further_tasks.md`](sdd_summary/40_further_tasks.md) com:
  prioridade + arquivos afetados + data. **Não** expanda o escopo silenciosamente.

---

## 12. Versionamento (Híbrido)

- Mantenha [`CHANGELOG.md`](CHANGELOG.md) localmente (formato Keep a Changelog).
- Regra de bump: `fix:`/`chore:` → **PATCH**, `feat:` → **MINOR**, `BREAKING CHANGE` / `!` → **MAJOR**.
- GitHub Actions (`.github/workflows/release.yml`) gera as releases oficiais.
- **Nunca apague entradas do CHANGELOG — só acrescente.** Ele é a memória viva do projeto.

---

## 13. Comandos

> _Comandos exatos de dev/build/test/deploy preenchidos pelo `BOOTSTRAP_PROMPT.md`._

| Ação | Comando |
|--------|---------|
| Instalar | `<preenchido>` |
| Dev | `<preenchido>` |
| Build | `<preenchido>` |
| Test | `<preenchido>` |
| Lint | `<preenchido>` |
| Deploy | `<preenchido>` |

---

## 14. Protocolo de Documentação

Veja [`sdd_summary/00_skill_documenting.md`](sdd_summary/00_skill_documenting.md).
Todo doc de feature vive em `sdd_summary/`. O índice é o mapa. Mantenha os docs vivos via
o Protocolo Pós-Tarefa (§5).
