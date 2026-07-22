# plans/ — Contratos de Execução

Este diretório guarda as specs (plans) que tornam a execução autônoma segura.

```
plans/
├── active/     # DRAFT | APPROVED | IN_PROGRESS — o trabalho atual
├── done/       # DONE | ABANDONED — seguro para arquivar/apagar
├── _TEMPLATE.plan.md            # copie isto para iniciar um plano
└── _TEMPLATE.clarification.md   # copie isto primeiro para features grandes/ambíguas
```

## Ciclo de vida
```
DRAFT ──▶ APPROVED ──▶ IN_PROGRESS ──▶ DONE
  └────────────▶ ABANDONED
```

## Regras
- Um plano = um objetivo.
- Nenhum código de produção até o Status ser **APPROVED** (uma parada obrigatória).
- Para features grandes/ambíguas, resolva um `.clarification.md` **primeiro**.
- Ao concluir, mova o arquivo de `active/` para `done/`.

Veja [`sdd_summary/00_how_to_plan.md`](../sdd_summary/00_how_to_plan.md) para o protocolo completo.
