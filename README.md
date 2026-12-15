# Antigravity Swarm — Adaptive Budget Kit (v1.2)

Kit de orquestração econômica para o **Google Antigravity** (regras `AGENTS.md`, skills com *progressive disclosure* e modo `/swarm`), adaptado do *Kit de Orquestração IA Plus v1.1 (Adaptive Budget)*.

**Objetivo:** maximizar **entregas verificáveis por janela de uso** com **Enxame Enxuto (Lean Swarm)** — usando múltiplos agentes apenas quando há ganho real, evitando desperdício de cota com releitura de contexto, paralelismo prematuro ou revisões duplicadas.

---

## Estrutura do Repositório

```text
.
├── README.md                                         # Documentação e guia de uso
├── AGENTS.template.md                                # Regras centrais (copiar como AGENTS.md no projeto alvo)
├── .agents/
│   └── skills/
│       └── swarm-adaptive-budget/
│           ├── SKILL.md                              # Protocolo do Coordinator no /swarm (carregado sob demanda)
│           └── references/
│               ├── budget.md                         # Modos Balanced/Economy/Performance/Critical no /swarm
│               ├── briefs.md                         # Prompts do usuário + templates de brief para workers
│               └── ui-validation.md                  # Protocolo de fidelidade visual (sob demanda)
└── .ai/                                              # Memória viva do projeto (1 pasta por repositório)
    ├── ARCHITECTURE.md                               # Mapa técnico, contratos e invariantes
    ├── CURRENT_TASK.md                               # Tarefa ativa, critérios, plano curto e orçamento
    ├── DECISIONS.md                                  # ADRs de decisões arquiteturais relevantes
    ├── HANDOFF.md                                    # Transferência curta (<=15 linhas úteis) + "Não repetir"
    ├── PROJECT_STATE.md                              # Estado atual do projeto e comandos de build/teste
    ├── ROADMAP.md                                    # Etapas 0–3 e regra de dimensionamento
    ├── TEST_RESULTS.md                               # Evidências reais de testes/build
    └── WINDOW_LOG.md                                 # Calibração opcional de janelas de uso
```

---

## Instalação

### 1. Instalar a Skill Globalmente (recomendado — funciona em todos os projetos)

**Windows (PowerShell):**
```powershell
git clone https://github.com/neandertalzinhozinho/antigravity-swarm-adaptive-budget.git
$dst = "$HOME\.gemini\config\skills\swarm-adaptive-budget"
New-Item -ItemType Directory -Path $dst -Force | Out-Null
Copy-Item -Path ".\antigravity-swarm-adaptive-budget\.agents\skills\swarm-adaptive-budget\*" -Destination $dst -Recurse -Force
```

**macOS / Linux (Bash):**
```bash
git clone https://github.com/neandertalzinhozinho/antigravity-swarm-adaptive-budget.git
mkdir -p ~/.gemini/config/skills/swarm-adaptive-budget
cp -r ./antigravity-swarm-adaptive-budget/.agents/skills/swarm-adaptive-budget/* ~/.gemini/config/skills/swarm-adaptive-budget/
```

### 2. Adicionar o Kit a um Projeto Novo

Copie para a raiz do seu projeto:
1. A pasta `.ai/`
2. O arquivo `AGENTS.template.md` renomeado para **`AGENTS.md`**
3. *(Opcional se não instalou globalmente ou quiser versionar para o time)* A pasta `.agents/`

### 3. Atualizar um Projeto Existente (com `.ai/` já preenchido)

- Faça backup ou garanta a árvore limpa no Git.
- **Não sobrescreva** `CURRENT_TASK.md`, `PROJECT_STATE.md`, `ROADMAP.md`, `ARCHITECTURE.md`, `DECISIONS.md`, `HANDOFF.md`, `TEST_RESULTS.md` ou `WINDOW_LOG.md` já preenchidos.
- Incorpore as regras de `AGENTS.template.md` ao seu `AGENTS.md` preservando instruções locais.

---

## Modos de Economia no `/swarm`

| Modo | Quando usar | Limite de Workers | Política de Modelo e Validação |
|---|---|---|---|
| **Balanced** *(padrão)* | Trabalho normal | 0 ou 1 (`executor`, `inherit`) | Modelo padrão; 1 etapa verificável por vez; mesmo executor implementa e testa. |
| **Economy** | Saldo baixo, tarefa simples ou fechamento | 0 novos (ou 1 em modelo leve) | Menor esforço adequado; zero paralelismo; sem validador separado; foco em fechar e salvar `HANDOFF.md`. |
| **Performance** | Mudança difícil/grande com margem confirmada | Até 2 paralelos (`share`) se fatias disjuntas | Modelo padrão nos executores; forte para arquitetura/bloqueio; validador independente só em risco alto. |
| **Critical** | Bloqueio após 2 tentativas ou risco alto | 1 focado (`inherit`) | Escala worker travado via `swarm(action="model")` ou 1 `architect`/`validator` forte; nunca sacrificar segurança. |

### Princípios-Chave no Antigravity `/swarm`
- **Progressive Disclosure:** `AGENTS.md` fica enxuto (~2 KB) na carga inicial; `budget.md`, `briefs.md` e `ui-validation.md` só entram no contexto quando necessários.
- **Roteamento Real de Modelos:** o Coordinator consulta `swarm(action="models")` uma única vez e escala modelos in-place com `swarm(action="model")` preservando a conversa (sem `kill` + `add`).
- **Contexto Limpo (`fresh` por padrão):** workers nascem limpos lendo apenas `.ai/CURRENT_TASK.md`, `.ai/HANDOFF.md` (<=15 linhas úteis) e arquivos-alvo. `fork` só entra quando evitar releitura cara.
- **Zero Recursão:** workers são proibidos de spawnar helpers ou subagentes sem autorização do Coordinator.
- **Isolamento Seguro:** `workspace: "inherit"` para executor único e leitores/validadores; `workspace: "share"` somente quando 2 autores editarem arquivos em paralelo (sempre integrando antes do `kill`).
- **Regra das 2 Tentativas:** após 2 tentativas fundamentadas sem progresso, o worker para, registra evidências e reporta ao Coordinator para reavaliar ou escalar.

---

## Prompts Prontos para Uso Diário

Todos os prompts do usuário e templates de `brief` para workers estão em [`.agents/skills/swarm-adaptive-budget/references/briefs.md`](./.agents/skills/swarm-adaptive-budget/references/briefs.md).

### Prompt Principal v1.2 (Balanced — uso diário)
> `/swarm` Siga `AGENTS.md` e ative a skill `swarm-adaptive-budget`. Modo `Balanced`. Leia `.ai/CURRENT_TASK.md` e `.ai/PROJECT_STATE.md` (e `.ai/HANDOFF.md` apenas se for retomada). Escolha a menor etapa autorizada com entrega funcional verificável. Use Lean Swarm (0 ou 1 worker `executor` `fresh` em `inherit`; sem auditoria global nem paralelismo desnecessário). Planeje brevemente (3–5 passos), implemente, valide com testes direcionados e registre checkpoint curto em `.ai/`. Busque concluir 1 etapa verificável; só inicie uma segunda após validar a primeira e se houver margem.

### Retomada após Limite ou Troca de Sessão
> `/swarm` Siga `AGENTS.md` e `swarm-adaptive-budget`. Leia `.ai/HANDOFF.md`, `.ai/CURRENT_TASK.md` e `git status`. Continue exatamente do checkpoint registrado sem repetir investigações já listadas em "Não repetir". Finalize validações pendentes antes de abrir nova etapa.

---

## Referências Internas
- [AGENTS.template.md](./AGENTS.template.md) — Regras centrais para Coordinator e Workers
- [SKILL.md](./.agents/skills/swarm-adaptive-budget/SKILL.md) — Protocolo de orquestração do Coordinator
- [budget.md](./.agents/skills/swarm-adaptive-budget/references/budget.md) — Modos, faixas de saldo observado e disciplina de contexto
- [briefs.md](./.agents/skills/swarm-adaptive-budget/references/briefs.md) — Prompts do usuário e templates de `brief`
- [ui-validation.md](./.agents/skills/swarm-adaptive-budget/references/ui-validation.md) — Protocolo de fidelidade visual
