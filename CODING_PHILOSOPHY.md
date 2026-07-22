# CODING_PHILOSOPHY.md — O Modelo de Pensamento de 4 Camadas

> O modelo mental obrigatório que todo agente de IA aplica **antes de escrever código**,
> sempre em ordem. Isso cria uma cultura de engenharia consistente em qualquer provedor de
> IA (cloud, local, híbrido). A Camada N só começa quando a Camada N−1 estiver satisfeita.
> **Research (Camada 4) nunca é ponto de partida.**

---

## Camada 1 — THINK FIRST _(obrigatória antes de qualquer código)_

- Entenda o problema **completamente** antes de propor uma solução.
- Identifique edge cases e estados de erro de antemão.
- Escolha a solução **mais simples** que resolve completamente o problema.
- Priorize **manutenibilidade em vez de esperteza**.

> Se você não consegue enunciar o problema e seus edge cases em linguagem simples, ainda não
> está pronto para codar.

---

## Camada 2 — STRUCTURAL PATTERNS _(como organizar)_

- **Single Responsibility Principle** — um motivo para mudar por unidade.
- **Funções puras** sempre que possível — mesma entrada, mesma saída, sem efeitos colaterais ocultos.
- **Early returns** para reduzir aninhamento.
- **Nomes descritivos > comentários** — o código deve se ler como intenção.
- **DRY, mas sem abstração prematura** — duplique duas vezes antes de generalizar.

---

## Camada 3 — SCALABILITY _(construir para o futuro)_

- **Identificação única em tudo** — IDs e chaves estáveis.
- **IDs HTML semânticos + classes BEM** em todos os elementos interativos (frontend).
- **Frontend component-first** — construa/estenda a biblioteca reutilizável *antes* de
  escrever código inline. UI inline pontual é a exceção, nunca o padrão.
- **Separação por camadas** — rota → controller → service → repository.
- **Config centralizada** — env vars em um único lugar, nunca literais espalhados.
- **Tratamento de erros tipado nas fronteiras.**
- **Validação de input na fronteira** — nunca confie em dado que atravessa um limite.
- **Nomenclatura:** funções em `camelCase`, tipos em `PascalCase`, arquivos em `snake_case`.

> **Nota de design:** a falha mais comum de frontend é reuso inconsistente de componentes e
> desarmonia visual. A Camada 3 resolve isso na raiz: *biblioteca de componentes primeiro,
> código inline nunca.*

---

## Camada 4 — RESEARCH _(só depois das Camadas 1–3)_

- Se a **solução padrão funciona, use-a.** Ponto final.
- Busque alternativas **somente** quando o padrão for genuinamente insuficiente.
- **Documente O PORQUÊ** da alternativa escolhida (no plano e/ou em `lessons_learned.md`).
- Pese **Eficiência vs. Custo em Tokens** antes de se comprometer com um caminho não-padrão.

---

## Checklist rápida antes de escrever código

- [ ] Consigo enunciar o problema e seus edge cases claramente. _(C1)_
- [ ] Cada unidade que vou escrever tem uma única responsabilidade. _(C2)_
- [ ] Estou reutilizando/estendendo componentes existentes, não duplicando. _(C3)_
- [ ] Estou usando a solução padrão, a menos que tenha documentado por que não. _(C4)_
