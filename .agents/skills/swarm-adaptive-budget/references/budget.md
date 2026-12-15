# Adaptive Budget no Antigravity `/swarm`

Meta operacional: **1 entrega completa e verificável por janela de uso**; segunda apenas após validar a primeira e se houver margem. Nunca invente saldo, cota restante ou tempo de janela.

---

## 1. Modos de Operação

| Modo | Quando usar | Limite de Workers | Política de Modelo e Validação |
|---|---|---|---|
| **Balanced** *(padrão)* | Trabalho normal | 0 ou 1 (`executor`, `inherit`) | Modelo padrão; 1 etapa por vez; mesmo executor implementa e testa. |
| **Economy** | Saldo baixo, tarefa simples ou fechamento | 0 novos (ou 1 em modelo leve) | Menor esforço adequado; zero paralelismo; sem validador separado; foco em fechar e salvar `HANDOFF.md`. |
| **Performance** | Mudança difícil/grande com margem confirmada | Até 2 paralelos (`share`) se fatias disjuntas | Modelo padrão nos executores; forte para arquitetura/bloqueio; validador independente só em risco alto. |
| **Critical** | Bloqueio após 2 tentativas ou risco alto (segurança/dados/contrato) | 1 focado (`inherit`) | Escala worker travado via `swarm(action="model")` ou 1 `architect`/`validator` forte; nunca sacrificar segurança. |

---

## 2. Política por Saldo Observado (Heurística)

Use apenas quando o usuário informar o saldo ou houver sinal real de cota na interface. Se houver vários limites, respeite o mais restritivo.

| Saldo informado | Ação no `/swarm` |
|---|---|
| **Acima de 60%** | Modo `Balanced` (ou `Performance` se justificado). Concluir 1ª etapa; avaliar 2ª somente após validar. |
| **35% – 60%** | Concentrar na etapa atual; cortar tarefas opcionais e revisões não essenciais; manter <=1 worker ativo. |
| **20% – 35%** | Mudar para **`Economy`**. Não abrir nova etapa nem spawnar novos workers; concluir validação essencial e salvar checkpoint. |
| **Abaixo de 20%** | Reserva estrita para fechamento e `HANDOFF.md`. Se não couber validação completa, interromper em estado retomável e registrar o que falta. |
| **Desconhecido** *(padrão)* | Política conservadora: 1 unidade pequena por vez, 0 ou 1 worker em `Balanced`, evitar paralelismo e modelos pesados por padrão. |

---

## 3. Disciplina de Contexto no `/swarm`

- **Leitura cirúrgica:** leia primeiro `.ai/CURRENT_TASK.md` e `.ai/PROJECT_STATE.md`; `.ai/HANDOFF.md` na retomada. Use busca por símbolo, `git diff` e trechos específicos em vez de arquivos inteiros.
- **`fresh` vs `fork`:**
  - Use **`fresh`** (padrão) sempre que o worker puder começar com um `brief` enxuto + `.ai/HANDOFF.md` (<=15 linhas). Evita carregar histórico longo do Coordinator.
  - Use **`fork`** apenas quando o membro de origem já tiver mapeado um problema complexo e recomeçar do zero exigiria reler os mesmos arquivos pesados.
- **`inherit` vs `share`:**
  - Leitores, validadores e executor único usam **`inherit`** (sem custo de cópia nem merge).
  - Use **`share`** somente quando 2 executores forem editar arquivos ao mesmo tempo.
- **Logs e saídas:** nunca cole logs completos no quadro do swarm ou no `HANDOFF.md`; preserve o log local e cite apenas o erro/linha relevante.
- **Sem polling e sem loops:** workers `waiting` custam zero tokens. Não crie ciclos ilimitados; após 2 tentativas fundamentadas sem progresso, reavalie ou escale via `swarm(action="model")`.
- **Calibração opcional:** registre em `.ai/WINDOW_LOG.md` apenas dados realmente observados (nunca estimativas inventadas).
