---
name: security-check
description: Secrets and sensitive-data audit checklist. Use before every commit and whenever touching auth, config, env vars, logging, or external inputs.
---

# Skill: Security Check

> Uma auditoria rápida, guiada por checklist. Ideal para delegar a um sub-agente (veja
> `subagent-orchestration`). Rode antes de todo commit e sempre que mexer em auth, config,
> fronteiras de I/O ou logging.

## Segredos & config
- [ ] Nenhum `.env` ou segredo real está staged/commitado. Só `.env.example` com placeholders `***`.
- [ ] Sem API keys, tokens, senhas ou connection strings hard-coded.
- [ ] Segredos vêm de env/gerenciador de secrets, referenciados em **um único** módulo de config centralizado.

## Logging & saída
- [ ] Sem segredos, tokens ou PII em logs, mensagens de erro ou telemetria.
- [ ] Valores sensíveis mascarados como `***` em docs e saídas de exemplo.

## Input & fronteiras
- [ ] Todo input externo (usuário, rede, arquivos) é validado na fronteira.
- [ ] Queries são parametrizadas — sem superfície de SQL construído por string / command injection.
- [ ] Saída é codificada/escapada para o seu destino (HTML, shell, SQL) para prevenir injection/XSS.

## AuthN / AuthZ
- [ ] Toda rota/ação protegida verifica autenticação **e** autorização.
- [ ] Nenhuma decisão de segurança depende só de checagens no client-side.

## Dependências
- [ ] Nenhuma dependência com vulnerabilidade conhecida introduzida (`npm audit` / `pip-audit` / equivalente).
- [ ] Novas dependências são confiáveis e realmente necessárias.

## Ao encontrar um problema
- **Dentro do escopo da tarefa** → conserte agora.
- **Fora do escopo** → registre em `sdd_summary/40_further_tasks.md` como **🔴 P1** e sinalize ao humano.
