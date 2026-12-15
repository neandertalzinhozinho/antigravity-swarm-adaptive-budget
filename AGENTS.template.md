# AGENTS.md — Entrega Incremental com Adaptive Budget (Antigravity)

> Aplicável ao agente principal, ao Coordinator e a todos os Workers em `/swarm`.

## 1. Início e leitura econômica
- Leia primeiro `.ai/CURRENT_TASK.md` e `.ai/PROJECT_STATE.md`; leia `.ai/HANDOFF.md` apenas na retomada ou quando indicado no `brief`.
- Carregue demais arquivos de `.ai/` (`ROADMAP`, `ARCHITECTURE`, `DECISIONS`, `TEST_RESULTS`) somente sob demanda.
- Para sessões `/swarm` ou decisões de orçamento/roteamento, ative a skill `swarm-adaptive-budget`.
- Preserve regras locais e alterações não commitadas do usuário.

## 2. Meta e disciplina de execução
- **Meta:** concluir **1 etapa verificável** por janela de uso (entrega funcional/testável, não apenas planejamento); iniciar uma segunda somente após validar a primeira e se houver margem.
- **Modo padrão:** `Balanced`, escopo pequeno, menor fluxo confiável. Não faça auditoria global, planejamento extenso nem mudanças fora do escopo.
- **Plano curto:** 3–5 passos bastam. Planeje brevemente, implemente, teste e finalize sem pedir confirmação a cada passo já autorizado.
- **Ferramentas locais primeiro:** use busca localizada, Git, compiladores, linters e testes direcionados antes de ampliar escopo. Não despeje logs completos; extraia apenas erros relevantes.

## 3. Regras no modo `/swarm`
- **Lean Swarm:** não spawne workers para tarefas pequenas/localizadas; prefira 0 ou 1 worker em `Balanced`.
- **Zero recursão:** Workers **não** devem chamar `swarm(action="add")` nem invocar subagentes sem autorização explícita do Coordinator.
- **Contexto limpo:** prefira workers `fresh` com `brief` cirúrgico + `.ai/HANDOFF.md` curto (<=15 linhas). Use `fork` apenas se reaproveitar contexto já carregado evitar releitura cara.
- **Sem duplicação:** o mesmo Executor implementa e roda testes direcionados; Validador independente só entra em risco alto ou marco crítico.

## 4. Qualidade, bloqueios e orçamento
- Nunca omita validações essenciais para economizar e nunca marque tarefa concluída sem evidência real.
- Nunca invente saldo, cota restante, tempo de janela ou resultados de teste. Com saldo desconhecido, use a política conservadora (unidade pequena, sem paralelismo nem modelo pesado por padrão).
- **Regra das 2 tentativas:** após 2 tentativas fundamentadas sem progresso, pare, documente evidências e reavalie/escale (no `/swarm`, reporte ao Coordinator para avaliar `swarm(action="model")` ou mudança de estratégia). Nunca repita cegamente.
- **Checkpoints:** após cada unidade coerente (ou antes de trocar modelo / encerrar), atualize apenas os documentos afetados (`.ai/CURRENT_TASK.md`, `.ai/HANDOFF.md` e `.ai/TEST_RESULTS.md` quando houver execução).
- **Segurança:** não execute ações destrutivas, commits, pushes ou publicações sem autorização explícita; não introduza dependências nem mudanças arquiteturais de alto risco sem justificativa registrada em `.ai/DECISIONS.md`.
- **Entrega final enxuta:** informe etapa, mudanças, testes executados, pendências/bloqueios e próximo passo.
