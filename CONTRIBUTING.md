# Contribuindo com o sdd-core

Obrigado por ajudar a melhorar o sdd-core. Este projeto **pratica o que prega** —
contribuições seguem o mesmo protocolo que o framework impõe.

## Workflow

1. **Abra uma issue primeiro** para qualquer coisa além de um typo (use os templates em
   `.github/ISSUE_TEMPLATE/`).
2. **Crie uma branch** a partir de `main`: `feat/<slug>`, `fix/<slug>`, ou `docs/<slug>`.
3. **Escreva um plano** para mudanças não-triviais (`plans/_TEMPLATE.plan.md`) e consiga
   aprovação antes de implementar — sim, nós dogfoodamos o Quality Gate.
4. **Commit** usando [Conventional Commits](#formato-de-commit).
5. **Atualize docs + CHANGELOG** como parte da mudança (Protocolo Pós-Tarefa).
6. **Abra um PR** usando o checklist em `.github/PULL_REQUEST_TEMPLATE.md`.

## Formato de commit

```
type(scope): subject
```
`feat` → minor · `fix`/`chore`/`refactor`/`perf` → patch · `feat!` ou `BREAKING CHANGE:` → major.
Tabela completa: [`sdd_summary/31_version_history.md`](sdd_summary/31_version_history.md).

## Estratégia de branches

- `main` — sempre lançável (releasable).
- Branches de feature/fix de vida curta → PR → squash merge.

## Requisitos antes de pedir revisão

- [ ] A mudança segue `CODING_PHILOSOPHY.md` (4 camadas).
- [ ] `AGENTS.md` permanece a fonte única de verdade (espelhos não duplicados).
- [ ] Links Markdown são válidos (caminhos relativos resolvem).
- [ ] Docs e `CHANGELOG.md` atualizados.
- [ ] Mensagens de commit no padrão conventional.

## Hooks locais (opcional, mas recomendado)

Para projetos que instalam o sdd-core, recomendamos **Husky + commitlint + lint-staged**:
```bash
npm i -D husky @commitlint/{cli,config-conventional} lint-staged
npx husky init
echo 'npx --no -- commitlint --edit "$1"' > .husky/commit-msg
```
Veja `BOOTSTRAP_PROMPT.md` para orientação de setup adaptada à stack detectada.

## Código de conduta

Seja gentil, seja preciso, presuma boa fé. Use `they/them` (ou equivalente neutro em
português) quando os pronomes de um contribuidor forem desconhecidos.
