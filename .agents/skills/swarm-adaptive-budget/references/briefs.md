# Briefs para `/swarm` e Prompts do Usuário (v1.2)

## Parte A — Prompts para o Usuário (copiar e colar no chat)

### 1. Execução Econômica — Prompt Principal v1.2 (uso diário com `/swarm`)
> /swarm Siga `AGENTS.md` e ative a skill `swarm-adaptive-budget`. Modo `Balanced`. Leia `.ai/CURRENT_TASK.md` e `.ai/PROJECT_STATE.md` (e `.ai/HANDOFF.md` apenas se for retomada). Escolha a menor etapa autorizada com entrega funcional verificável. Use Lean Swarm (0 ou 1 worker `executor` `fresh` em `inherit`; sem auditoria global nem paralelismo desnecessário). Planeje brevemente (3–5 passos), implemente, valide com testes direcionados e registre checkpoint curto em `.ai/`. Busque concluir 1 etapa verificável; só inicie uma segunda após validar a primeira e se houver margem.

### 2. Modo Economy (saldo baixo / fechamento rápido)
> /swarm Siga `AGENTS.md` e `swarm-adaptive-budget` em modo `Economy`. Não abra nova etapa nem spawne novos workers além do estritamente necessário. Conclua a unidade atual em `.ai/CURRENT_TASK.md`, rode apenas validações essenciais e atualize `.ai/HANDOFF.md` (<=15 linhas úteis) para retomada segura.

### 3. Modo Performance (fatias independentes com margem)
> /swarm Siga `AGENTS.md` e `swarm-adaptive-budget` em modo `Performance`. Divida a entrega atual em no máximo 2 fatias com arquivos disjuntos. Use `workspace: "share"` para executores paralelos, integre as alterações no workspace principal antes de dar `kill`, valide com testes reais e registre evidências em `.ai/TEST_RESULTS.md`.

### 4. Retomada após Limite ou Troca de Sessão
> /swarm Siga `AGENTS.md` e `swarm-adaptive-budget`. Leia `.ai/HANDOFF.md`, `.ai/CURRENT_TASK.md` e `git status`. Continue exatamente do checkpoint registrado sem repetir investigações já listadas em "Não repetir". Finalize validações pendentes antes de abrir nova etapa.

---

## Parte B — Templates de `brief` para o Coordinator usar em `swarm(action="add")`

> Substitua os campos `[entre colchetes]` mantendo o `brief` curto e objetivo.

### Worker `executor` (implementação + testes direcionados)
```text
Papel: Executor (Modo: [Balanced | Economy | Performance]).
Objetivo: [descrever entrega verificável em 1-2 frases].
Leia apenas: .ai/CURRENT_TASK.md, [se retomada: .ai/HANDOFF.md] e os arquivos [lista curta].
Escopo permitido: [arquivos/módulos]. Fora do escopo: [o que não tocar].
Critérios de aceitação:
- [critério objetivo 1]
- [critério objetivo 2]
Regras: siga AGENTS.md. Não spawne helpers nem subagentes. Não faça auditoria global. Implemente alterações pequenas e coerentes, rode testes direcionados ([comando]), registre evidências em .ai/TEST_RESULTS.md e checkpoint curto em .ai/HANDOFF.md (<=15 linhas). Se ficar sem progresso após 2 tentativas fundamentadas, pare imediatamente e reporte evidências ao @coordinator.
```

### Worker `architect` (diagnóstico, risco e plano — só quando complexo)
```text
Papel: Arquiteto/Supervisor (Modo: [Performance | Critical]).
Objetivo: analisar [problema/requisito] sem editar código de produção.
Leia apenas: .ai/CURRENT_TASK.md, .ai/ARCHITECTURE.md (se relevante) e [arquivos-alvo].
Entregável: diagnóstico curto de causa/risco/alternativas, plano em 3-5 passos executáveis com critérios objetivos, e atualização de .ai/DECISIONS.md (se houver decisão arquitetural) + .ai/HANDOFF.md para o executor.
Regras: siga AGENTS.md. Não spawne helpers. Não implemente código a menos que @coordinator autorize explicitamente.
```

### Worker `validator` (revisão independente — só por risco alto ou marco crítico)
```text
Papel: Validador Independente (workspace: inherit, somente leitura/testes).
Objetivo: revisar o diff atual e os critérios de aceitação de .ai/CURRENT_TASK.md.
Foco: regressões, falhas de segurança/dados, casos de borda e lacunas de teste em [arquivos/diff].
Entregável: lista curta de achados classificados por severidade com evidência (arquivo:linha ou saída de teste) e limitações. Atualize .ai/TEST_RESULTS.md se executar verificações.
Regras: siga AGENTS.md. Não spawne helpers. Não reescreva código; reporte achados ao @coordinator.
```

### Worker `ui-auditor` (fidelidade visual — sob demanda)
```text
Papel: Auditor Visual.
Objetivo: validar fidelidade visual de [tela/componente] contra [referência].
Leia: .agents/skills/swarm-adaptive-budget/references/ui-validation.md e .ai/CURRENT_TASK.md.
Entregável: inventário objetivo de divergências (sistêmicas primeiro, depois detalhes), evidências reproduzíveis e registro em .ai/TEST_RESULTS.md.
Regras: siga AGENTS.md. Não spawne helpers. Não declare identidade visual sem evidência.
```
