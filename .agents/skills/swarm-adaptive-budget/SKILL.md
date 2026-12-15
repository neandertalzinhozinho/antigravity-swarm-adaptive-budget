---
name: swarm-adaptive-budget
description: >-
  Orchestrates Antigravity /swarm sessions and single-agent incremental delivery
  under Adaptive Budget rules (Balanced, Economy, Performance, Critical). Use
  when the user invokes /swarm with budget/economy constraints, asks to follow
  the Adaptive Budget orchestration kit, or works in a repository with .ai/
  state files (CURRENT_TASK.md, HANDOFF.md, PROJECT_STATE.md).
---

# Swarm Adaptive Budget — Protocolo de Orquestração Econômica

Objetivo: entregar **1 etapa funcional e verificável** por janela de uso com o menor fluxo confiável. Abrir uma segunda etapa somente após validar a primeira e se houver margem.

> **Regra de ativação do `/swarm`:** Nunca chame a ferramenta `swarm` por conta própria se o usuário não tiver invocado `/swarm` e não houver swarm ativo. Fora de `/swarm`, aplique as mesmas regras de economia em modo agente único.

---

## Fluxo do Coordinator (Passo a Passo)

### 1. Diagnóstico Mínimo (sem auditoria global)
1. Leia `.ai/CURRENT_TASK.md` e `.ai/PROJECT_STATE.md` (se existirem). Leia `.ai/HANDOFF.md` apenas na retomada.
2. Confira o estado real do repositório (`git status` / arquivos-alvo) sem varrer o projeto inteiro.
3. Defina o **modo ativo** (padrão: `Balanced`; ou o modo informado pelo usuário: `Economy`, `Performance`, `Critical`). Consulte [references/budget.md](./references/budget.md) se houver dúvida sobre faixas de saldo ou restrições do modo.

### 2. Decisão de Roteamento (Antes de Delegar)
Escolha o **menor fluxo confiável** antes de spawnar qualquer worker:

1. **Tarefa simples / localizada (1–2 arquivos, baixo risco):**
   - Execute diretamente (0 workers) ou delegue para 1 worker leve/rápido apenas se já houver swarm ativo e isso evitar poluir o contexto do Coordinator.
2. **Tarefa normal (`Balanced`, padrão):**
   - **1 worker `executor`** no modelo padrão (`workspace: "inherit"`). Ele planeja brevemente, implementa e roda testes direcionados.
3. **Tarefa complexa mas separável (`Performance` ou risco médio/alto):**
   - Coordinator (ou 1 `architect` se necessário) quebra em fatias pequenas com critérios objetivos e atualiza `.ai/CURRENT_TASK.md` + `.ai/HANDOFF.md`.
   - Só use **2 executores paralelos** (`workspace: "share"` ou `tasks: [...]`) quando as fatias tocarem **arquivos disjuntos**, houver margem de cota e ganho demonstrável.
4. **Tarefa complexa e interdependente (`Performance` / `Critical`):**
   - **1 único worker forte** (sem paralelismo) para evitar dois modelos lendo os mesmos arquivos.
5. **Auditoria de UI / fidelidade visual:**
   - Carregue [references/ui-validation.md](./references/ui-validation.md) apenas quando a tarefa envolver validação visual.

### 3. Seleção Real de Modelos no `/swarm`
- Em um `/swarm` novo, chame `swarm(action="models")` **uma única vez** para ver os modelos realmente disponíveis. Não invente nomes de modelos nem suponha que um alternativo sempre custa menos.
- Mapeie mentalmente em 3 tiers reais disponíveis:
  - **Leve/Rápido:** tarefas mecânicas, buscas focadas, modo `Economy`.
  - **Padrão (Balanced):** modelo do próprio Coordinator (omitir `model` no `add`) para execução normal.
  - **Forte/Raciocínio:** arquitetura complexa, risco alto, bloqueio persistente (`Performance`/`Critical`).
- **Troca in-place:** se um worker travar após 2 tentativas ou bater limite de cota/capacidade, use `swarm(action="model", name="...", model="...")` enquanto ele estiver `waiting` (preserva a conversa sem reconstruir contexto). Nunca faça `kill` + `add` para trocar modelo.

### 4. Como Spawnar Workers com Economia
Consulte [references/briefs.md](./references/briefs.md) para copiar o template do papel (`executor`, `architect`, `validator`, `ui-auditor`, `retomada`).

Regras obrigatórias em todo `brief`:
- **Contexto `fresh` por padrão:** passe no `brief` apenas: objetivo, arquivos-alvo, critérios de aceitação, modo de orçamento e instrução para ler `.ai/CURRENT_TASK.md` + `.ai/HANDOFF.md` (se existir).
- **Use `fork` apenas** quando o worker precisar continuar uma investigação densa já em memória onde reler tudo sairia mais caro.
- **Workspace econômico:** `workspace: "inherit"` para 1 executor ou qualquer leitor/validador; `workspace: "share"` somente quando 2+ autores editarem arquivos simultaneamente.
- **Proibição de recursão:** todo `brief` deve proibir o worker de chamar `swarm(action="add")` ou spawnar subagentes sem autorização do Coordinator.
- **Custo zero em repouso:** workers `waiting` não consomem tokens; não faça polling nem mande mensagens desnecessárias.

### 5. Bloqueios, Validação e Encerramento
- **Regra das 2 tentativas:** se um worker falhar 2 vezes fundamentadas sem progresso, ele deve parar e reportar evidências. O Coordinator reavalia escopo, troca estratégia ou escala modelo via `swarm(action="model")`.
- **Sem revisão duplicada por padrão:** o mesmo `executor` valida com testes direcionados. Acione um `validator` independente (`workspace: "inherit"`) apenas em risco alto, segurança/dados, contrato público ou marco crítico.
- **Integração antes do `kill`:** se usou `workspace: "share"` ou `"branch"`, integre/mescle as alterações no workspace principal **antes** de chamar `swarm(action="kill")` (o `kill` apaga o workspace isolado permanentemente).
- **Checkpoint obrigatório:** antes de encerrar a etapa ou ao atingir saldo baixo, atualize apenas os arquivos afetados em `.ai/` (`CURRENT_TASK.md`, `HANDOFF.md` <=15 linhas úteis, `TEST_RESULTS.md` e opcionalmente `WINDOW_LOG.md`).
- **Resumo final curto:** entregue etapa concluída, arquivos alterados, testes executados (com resultado real), pendências e próximo passo.
