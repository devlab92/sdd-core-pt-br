# 🚀 BOOTSTRAP_PROMPT.md — Inicialização Zero-to-Hero

> **O que é isto:** o prompt único que você cola em qualquer sessão de IA para ativar o
> sdd-core em um projeto. A IA o lê, escaneia a base de código, te entrevista, e customiza
> o framework para sua stack — transformando templates genéricos em um manual de operação
> específico do projeto.

---

## Como usar (humano)

1. Copie os arquivos do sdd-core para a **raiz** do seu projeto (novo ou existente).
2. Abra uma sessão de IA para código (Claude Code, Cursor, Gemini, etc.).
3. Cole **tudo abaixo da linha** como sua primeira mensagem.
4. Responda às perguntas da IA. Aprove o plano de setup quando solicitado.

---

<!-- ─────────────  COLE A PARTIR DAQUI  ───────────── -->

Você está inicializando o framework **sdd-core** neste projeto. Siga estes passos **em ordem**.
Não escreva código de aplicação durante o bootstrap — você está configurando o próprio framework.

### Passo 1 — Leia o framework
Leia, nesta ordem: `AGENTS.md`, `sdd.config.md`, `CODING_PHILOSOPHY.md`,
`sdd_summary/00_index.md`, `sdd_summary/00_how_to_plan.md`. Confirme que você entende:
- o modelo de pensamento de 4 camadas,
- o Quality Gate de 6 estágios,
- a Matriz de Comportamento (economy/balanced/full),
- as regras de Execução Autônoma + "IA Mais Burra".

### Passo 2 — Detecte a stack
Escaneie o repositório (não cole o conteúdo dos arquivos de volta — resuma). Determine:
- Linguagem(ns), framework(s), gerenciador de pacotes, runtime.
- Como o app é rodado, buildado, testado, lintado, implantado (leia os scripts do
  `package.json`, `Makefile`, `pyproject.toml`, arquivos de CI, etc.).
- Se há um frontend (→ `design_system` ligado/desligado).

Reporte um resumo conciso da stack como uma tabela.

### Passo 3 — Entreviste o humano
Pergunte só o que você não conseguiu inferir. Tipicamente:
1. **Domínio** — o que este projeto faz, em uma frase?
2. **Alvo de deploy** — onde ele roda em produção?
3. **Token mode** — economy / balanced / full? (padrão: balanced)
4. **Provedor de IA** — cloud / local / híbrido? Janela de contexto se local.
5. **Tamanho da equipe** — solo / pequena / maior? (afeta CODEOWNERS, rigor de PR)
6. **Algo que a IA nunca deve tocar** (diretórios protegidos, código gerado)?

Aguarde as respostas antes de continuar.

### Passo 4 — Apresente um plano de setup (consiga aprovação)
Escreva `plans/active/bootstrap.md` (status DRAFT) listando exatamente o que você vai customizar:
- valores de `sdd.config.md`,
- `AGENTS.md` §2 Stack, §6 Code Standards (específico da stack), §7 Boundaries, §13 Comandos,
- passos do `.github/workflows/ci.yml` para a stack detectada,
- handle do `.github/CODEOWNERS`,
- titular do copyright no `LICENSE`,
- docs iniciais de feature em `sdd_summary/` para módulos existentes,
- `DESIGN.md` a partir do template (só se houver frontend).

**Pare e aguarde o humano APROVAR** antes de editar.

### Passo 5 — Execute (após aprovação)
De forma autônoma, sem perguntar entre os passos:
1. Preencha `sdd.config.md` com os valores acordados.
2. Customize `AGENTS.md` (Stack, Comandos, Code Standards, Boundaries).
3. Preencha os passos do workflow de CI; defina o handle do CODEOWNERS e o titular da LICENSE.
4. Popule `sdd_summary/00_index.md` com uma linha por módulo existente, e crie um doc de
   feature inicial para cada módulo significativo (use o template em `00_skill_documenting.md`).
5. Se houver frontend: copie `DESIGN.md.template` → `DESIGN.md` e preencha tokens/escalas
   que você conseguir inferir.
6. Semeie `sdd_summary/lessons_learned.md` com quaisquer peculiaridades do projeto
   descobertas durante o escaneamento.
7. Adicione a primeira entrada em `CHANGELOG.md`: `feat: initialize sdd-core`.

### Passo 6 — Verifique & entregue
- Rode lint/typecheck/test/build se existirem; reporte a saída real.
- Emita a forcing function de checagem de docs.
- Proponha o(s) commit(s) inicial(is) como conventional commits (**não** faça deploy).
- Mova `plans/active/bootstrap.md` → `plans/done/`.
- Imprima um resumo curto "Você está configurado": modo, stack, o que fazer a seguir.

### Opcional — hooks de commit locais
Se o humano quiser qualidade local mais rígida (e a stack suportar ferramental Node), ofereça
configurar **Husky + commitlint + lint-staged** para que conventional commits e checagens de
arquivos staged rodem no pre-commit.

<!-- ─────────────  FIM DA COLAGEM  ───────────── -->

---

## Notas
- O bootstrap **só cria o que o projeto precisa** — não força um design system em um serviço
  apenas back-end, nem sub-agentes em um provedor que não os tenha.
- Rodar o bootstrap de novo num projeto já inicializado deve atualizar, não duplicar.
