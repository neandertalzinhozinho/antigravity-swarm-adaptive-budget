# Roadmap

## Etapa 0 — Diagnóstico
- [ ] Identificar stack, estado do Git e comandos de build/teste.
- [ ] Registrar baseline, problemas conhecidos e requisitos.
- [ ] Definir prioridades e critérios verificáveis.

## Etapa 1 — Planejamento
- [ ] Dividir entregas em tarefas pequenas, com dependências e riscos.
- [ ] Validar arquitetura quando necessário.

## Etapa 2 — Implementação incremental
- [ ] Trabalhar em uma entrega verificável por vez (ou no máximo 2 fatias disjuntas em modo `Performance`).
- [ ] Compilar e testar cada alteração relevante.

## Etapa 3 — Validação e entrega
- [ ] Validar critérios, regressões e evidências.
- [ ] Acionar `validator` independente apenas se o risco justificar.
- [ ] Atualizar estado e registrar pendências.

Adapte as etapas ao projeto. Para cada marco, indique ID, escopo, dependências, critérios, status e evidência. Não marque itens sem verificação.

## Regra de dimensionamento
Divida marcos grandes em entregas verticais pequenas que possam ser verificadas independentemente. Priorize uma etapa com valor real, não duas etapas artificiais de planejamento. Classifique escopo como pequeno/médio/grande por dependências e risco, não por previsão inventada de tokens. Se grande, subdivida antes de implementar. Escolha a próxima etapa apenas depois de fechar a atual ou registrar bloqueio.
