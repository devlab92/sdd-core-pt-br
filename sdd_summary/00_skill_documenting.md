# 00_skill_documenting.md — Padrão de Documentação

> Como escrever e manter os docs de feature que vivem em `sdd_summary/`.
> Docs bons são a diferença entre uma IA que reaprende a base de código a cada sessão e uma
> que carrega um resumo de 200 linhas e já parte para o trabalho.

---

## Quando criar um doc

- Uma nova feature/módulo é adicionada → crie `sdd_summary/<feature>.md`.
- O domínio de um doc existente mudou → **atualize-o** (o Protocolo Pós-Tarefa força isso).
- O índice não tem linha para a área que você acabou de tocar → adicione uma.

## Quando atualizar um doc — a forcing function

Ao final de **toda** tarefa, emita:

> 📄 **`sdd_summary/` desatualizado?**
> Esta tarefa mudou lógica coberta por `<nome_doc>.md`.
> Devo atualizar o documento agora?

Este único prompt é o que impede a documentação de apodrecer em duas semanas.

---

## Template de doc de feature

```markdown
# <feature>.md — <Nome Humano>

> Propósito em uma linha.

## Visão geral
O que este módulo faz e por que existe. 2–4 frases.

## Mapa de layout
<Diagrama ASCII do fluxo principal ou das relações entre arquivos — opcional mas poderoso>

## Arquivos-chave
| Arquivo | Responsabilidade |
|------|----------------|
| `src/x/y.ts` | ... |

## Endpoints / interface pública
| Método / Export | Assinatura | Notas |
|-----------------|-----------|-------|
| `GET /api/...` | ... | ... |

## Dados / estado
Entidades-chave, formatos, invariantes.

## Problemas conhecidos / pegadinhas
- ...

## Docs relacionados
- [[outro_doc]]
```

---

## Regras

- **Enxuto e factual.** Sem prosa de marketing. Tabelas em vez de parágrafos.
- **Referencie, não cole.** Aponte para `arquivo:linha`; nunca copie código para um doc.
- **Um doc = um domínio.** Divida quando um doc ultrapassar ~200 linhas.
- **Mantenha o índice sincronizado.** Todo doc tem uma linha em [`00_index.md`](00_index.md).
- **Mapas de layout em ASCII** para qualquer coisa com fluxo não-óbvio.
- O idioma da documentação segue `doc_language` em [`sdd.config.md`](../sdd.config.md).
