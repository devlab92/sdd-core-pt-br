# 31_version_history.md — Histórico de Versões & Regras de Commit

> A narrativa legível por humanos de como o projeto evoluiu. Faz par com o
> [`CHANGELOG.md`](../CHANGELOG.md), orientado a máquina, na raiz do repositório.

---

## Conventional Commits (obrigatório)

Formato: `type(scope): subject`

| Tipo | Significado | Bump de SemVer |
|------|---------|-------------|
| `feat` | Nova feature | **MINOR** |
| `fix` | Correção de bug | **PATCH** |
| `refactor` | Mudança de código, sem mudança de comportamento | PATCH |
| `perf` | Melhoria de performance | PATCH |
| `docs` | Só documentação | — |
| `test` | Só testes | — |
| `chore` | Ferramental / deps / config | PATCH |
| `ci` | Mudanças de CI/CD | — |
| `build` | Sistema de build | — |

**Breaking change:** adicione `!` após o tipo (`feat!:`) ou um rodapé `BREAKING CHANGE:` → **MAJOR**.

Exemplos:
```
feat(orders): add status filter to order listing
fix(webhook): stop infinite loop on malformed payload
refactor!: rename authService.login → authService.authenticate
```

---

## Histórico de releases

> Uma linha por versão lançada. Mais recente no topo. Espelha os títulos do `CHANGELOG.md`.

| Versão | Data | Destaques |
|---------|------|------------|
| `0.1.0` | AAAA-MM-DD | Instalação inicial do sdd-core |
