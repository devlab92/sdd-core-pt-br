# 44_frontend_checklist.md — Checklist de UI Antes da Entrega

> Um gate genérico para rodar antes de considerar qualquer trabalho de UI "pronto". Aplica-se
> quando `design_system: true` em [`sdd.config.md`](../sdd.config.md). Estenda por projeto.
> Faz par com [`DESIGN.md.template`](../DESIGN.md.template).

---

## Estrutura & reuso
- [ ] Usou um **componente existente** ou estendeu a biblioteca — sem UI inline desnecessária (Camada 3).
- [ ] Todo elemento interativo tem um **`id` semântico** e **classe BEM**.
- [ ] Sem cores/espaçamentos hard-coded — só **tokens de design semânticos**.

## Acessibilidade (WCAG AA)
- [ ] Contraste de texto ≥ **4.5:1** (≥ **3:1** para texto grande e componentes de UI).
- [ ] Totalmente **navegável por teclado**; estados de foco visíveis.
- [ ] Imagens têm `alt`; ícones têm rótulos acessíveis.
- [ ] Formulários têm `<label>`s associados e mensagens de erro claras.

## Responsividade & estado
- [ ] Funciona mobile-first (teste em 360px) até desktop.
- [ ] Trata estados de **carregamento**, **vazio** e **erro** — não só o caminho feliz.
- [ ] Sem layout shift / salto de conteúdo ao carregar.

## Tematização
- [ ] Correto em temas **claro e escuro**.
- [ ] Respeita `prefers-color-scheme` e qualquer alternador de tema no app.

## Polimento
- [ ] Escala de espaçamento consistente; alinhada à grade.
- [ ] Transições sutis e consistentes.
- [ ] Sem erros ou avisos no console.
