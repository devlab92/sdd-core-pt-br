# lessons_learned.md — Memória de Auto-Aprendizado

> A memória entre sessões do projeto. A IA **acrescenta** aqui sempre que aprende algo que
> uma sessão futura desperdiçaria tokens redescobrindo: uma peculiaridade de biblioteca,
> um anti-padrão que já causou dor, uma convenção específica do projeto, uma decisão e
> seu raciocínio.
>
> **Só acrescente. Nunca apague.** Mais recente no topo.

---

## Como escrever uma entrada

```markdown
### AAAA-MM-DD — <título curto>
**Categoria:** padrão | anti-padrão | peculiaridade | decisão
**Contexto:** o que estávamos fazendo.
**Lição:** o aprendizado, formulado como regra para a próxima vez.
**Evidência:** `arquivo:linha` ou saída de comando que comprova.
```

Mantenha as entradas curtas. Uma lição por entrada. Ligue docs relacionados com `[[nome_doc]]`.

---

## Log

<!-- Novas entradas entram aqui, mais recentes primeiro. -->

### AAAA-MM-DD — (exemplo) Entrada semente
**Categoria:** decisão
**Contexto:** Bootstrap do sdd-core neste projeto.
**Lição:** A base de conhecimento é carregada pelo índice primeiro; mantenha docs de
feature abaixo de ~200 linhas.
**Evidência:** [[00_index.md]]
