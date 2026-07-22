# Política de Segurança

## Reportando uma vulnerabilidade

**Não abra uma issue pública para vulnerabilidades de segurança.**

Reporte de forma privada via um destes canais:
- **Security Advisories** do GitHub → "Report a vulnerability" (preferencial).
- E-mail para o mantenedor listado em `.github/CODEOWNERS`.

Por favor inclua:
- Uma descrição do problema e seu impacto.
- Passos para reproduzir (prova de conceito, se possível).
- Versão/commit afetado.

Você pode esperar uma confirmação em até **72 horas** e uma atualização de status em até
**7 dias**. Por favor nos dê uma janela razoável para corrigir antes da divulgação pública.

## Escopo

O sdd-core é um framework de documentação/templates — não entrega nenhum serviço em runtime.
Os riscos mais relevantes estão nos **workflows de CI/CD** (`.github/workflows/`) e nas
orientações que os projetos adotam.

## Regras de tratamento de segredos (impostas pelo framework)

- Nunca faça commit de `.env` ou segredos reais — só `.env.example` com placeholders `***`.
- Nunca logue segredos, tokens ou PII.
- Veja [`.agents/skills/security-check/SKILL.md`](.agents/skills/security-check/SKILL.md).

## Versões suportadas

O `main` mais recente e a última release marcada recebem correções de segurança.
