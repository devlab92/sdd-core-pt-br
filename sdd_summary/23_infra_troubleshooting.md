# 23_infra_troubleshooting.md — Log de Incidentes

> Um registro estruturado de incidentes de infraestrutura e operação, para que o mesmo
> incêndio nunca seja combatido duas vezes. Todo incidente segue
> **Sintoma → Causa → Solução → Prevenção**.
>
> **Só acrescente.** Mais recente no topo.

---

## Template de entrada

```markdown
### AAAA-MM-DD — <título curto do incidente>
**Severidade:** baixa | média | alta | crítica
**Sintoma:** o que foi observado (erros, métricas, relatos de usuários).
**Causa:** a causa raiz confirmada (não o palpite).
**Solução:** os passos/comandos exatos que resolveram.
**Prevenção:** a mudança que evita a recorrência (alerta, teste, guardrail, doc).
```

---

## Log

<!-- Novos incidentes entram aqui, mais recentes primeiro. -->

### AAAA-MM-DD — (exemplo) Entrada de template
**Severidade:** baixa
**Sintoma:** _descreva o que você viu._
**Causa:** _a causa raiz confirmada._
**Solução:** _a resolução exata._
**Prevenção:** _o que agora previne a recorrência._
