# Protocolo de Fidelidade Visual

Aplicável a projetos com protótipo de interface, design system ou jogos. Carregue este documento apenas quando a etapa envolver validação visual.

1. Identifique a referência original, resolução, escala/DPI, fontes, estados e assets. Não suponha detalhes ausentes.
2. Capture baseline da implementação nas mesmas condições da referência.
3. Faça inventário objetivo de divergências: posição, tamanho, alinhamento, espaçamento, tipografia, textos, cores, ícones, bordas e estados interativos.
4. Defina critérios objetivos e tolerâncias acordadas; não declare equivalência pixel a pixel sem medição adequada.
5. Corrija primeiro problemas sistêmicos (layout, escala, tokens/estilos compartilhados), depois detalhes por componente.
6. Use screenshots reproduzíveis, comparação visual e diffs de imagem quando disponíveis. Teste resoluções e estados relevantes preservando funcionalidade e acessibilidade.
7. Registre referência, screenshot final, divergências remanescentes e evidências em `.ai/TEST_RESULTS.md`.

## Divisão no `/swarm`
- **Coordinator / `ui-auditor`:** auditoria inicial e revisão de marco somente quando o risco visual justificar.
- **`executor`:** implementação e comparação iterativa usando ferramentas locais (captura, diff, build e testes).
