# Prompt 05 — Skills do Ciclo, Orquestração de Subagentes e Memória Local (Projetos Novos)

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (obrigatório — fecha o ciclo operacional reutilizável para todas as fases do `PLAN.md`).
- **Objetivo:** Criar as **Skills oficiais do Antigravity** em `.agents/skills/<nome>/SKILL.md` para orquestrar a implementação por waves (usando `define_subagent` / `invoke_subagent`, ou agentes customizados versionados em `.agents/agents/<nome>.md`, `run_workflow` para fan-out/pipelines paralelos ou `swarm` em quadro compartilhado, mantendo `EnableWriteTools: false` no revisor Builder-Validator), garantir TDD rigoroso e capturar aprendizados em `.agents/knowledge/`.

## 2. Pré-requisitos e Sessão Recomendada
- Passos `01` a `04` concluídos (Scaffold neutro verde).
- **Sessão:** **Nova conversa** na raiz do projeto.
- **Nota Antigravity vs. Android Studio:**
  - Skills `.agents/skills/*/SKILL.md` e memória `.agents/knowledge/` funcionam em qualquer IDE.
  - A delegação automática via `.agents/agents/*.md`, `define_subagent` / `invoke_subagent`, `run_workflow` (orquestração em Python embutido para waves/revisões multiângulo) e `swarm` (`/teamwork`) usa o runtime completo do Antigravity; caso rode fora dele (ex.: sessão simples sem subagentes), as skills orientam o fallback sequencial com abertura de **conversa nova limpa** para o `/review`.

## 3. Artefatos Antigravity Envolvidos
- `.agents/skills/implementar/SKILL.md`
- `.agents/skills/review/SKILL.md`
- `.agents/skills/entrega/SKILL.md`
- `.agents/skills/registrar-aprendizado/SKILL.md`
- `.agents/knowledge/INDEX.md`
- `.agents/rules/memoria-local.md` (`trigger: always_on`)

## 4. Prompt Pronto para Copiar

````markdown
Leia `SPEC.md`, `AGENTS.md` e `PLAN.md` na raiz do projeto.

Crie as Skills operacionais e a memória local 100% baseada em arquivos no padrão oficial do Google Antigravity:
- Crie cada skill exclusivamente em `.agents/skills/<nome-da-skill>/SKILL.md` (nome do arquivo `SKILL.md` em MAIÚSCULAS), sem criar pastas legadas de workflows.
- Em cada `SKILL.md`, o frontmatter YAML deve ter `name` (minúsculas/hífens, <= 64 chars) e `description` em terceira pessoa com triggers explícitos de quando usar e quando NÃO usar.
- Mantenha cada `SKILL.md` objetivo (abaixo de 150 linhas).

Crie exatamente estes artefatos:

### 1. Memória Local (`.agents/knowledge/INDEX.md` + `.agents/rules/memoria-local.md`)
- `.agents/knowledge/INDEX.md`: tabela inicial (`Data | Arquivo | Módulo | Categoria | Resumo em 1 linha`) explicando as 4 categorias (`bug`, `decision`, `pattern`, `failure`).
- `.agents/rules/memoria-local.md`: rule com `trigger: always_on` (máximo 15 linhas) instruindo o agente a consultar `.agents/knowledge/INDEX.md` antes de investigar bugs ou alterar decisões técnicas, lendo apenas os arquivos relevantes.

### 2. `.agents/skills/implementar/SKILL.md` (`name: implementar`)
Workflow para executar uma task ou fase/wave do `PLAN.md`:
1. Ler `AGENTS.md`, `SPEC.md`, `PLAN.md`, `.agents/state/tasks.json` e `.agents/knowledge/INDEX.md`.
2. Verificar se as dependências da task/fase já têm `"passes": true` no `tasks.json`.
3. **Execução por Waves (Paralelo vs. Sequencial)**:
   - Se a fase tiver muitas tasks independentes ou exigir pipeline em estágios (ex.: implementar em paralelo e depois revisar/agregar), prefira `run_workflow` (Python embutido, `agy 1.5.9+`) ou `swarm` (`/teamwork`, quadro compartilhado); para delegações pontuais (como um trabalhador isolado ou o revisor `code-reviewer`), use `define_subagent` + `invoke_subagent` com isolamento adequado (`inherit` para escopos disjuntos ou `branch`/`share` para editar em paralelo).
   - Se forem sequenciais ou sem suporte a subagentes, executar 1 task por vez em ordem.
4. **Ciclo TDD obrigatório em toda task**:
   - Escrever os testes críticos da task PRIMEIRO (RED) e rodar o comando de teste para **confirmar a falha** antes de implementar.
   - Implementar o mínimo necessário para passar (GREEN).
   - Refatorar mantendo os testes verdes (REFACTOR).
5. Atualizar `.agents/state/tasks.json` (`"status": "done"`, `"passes": true`, `"evidence": "<comando + resumo da saída>"`) e marcar o checkbox no `PLAN.md`.
6. Rodar o **Gate da Fase** definido no `PLAN.md` e acionar a skill `review` antes de liberar a próxima fase.

### 3. `.agents/skills/review/SKILL.md` (`name: review`)
Workflow Builder-Validator em contexto limpo e somente leitura:
- Instruir o agente a despachar um subagente revisor via `define_subagent` (`EnableWriteTools: false`) + `invoke_subagent`, entregando apenas `SPEC.md`, `AGENTS.md`, `PLAN.md`, `.agents/state/tasks.json` e os arquivos/diff da fase (nunca a conversa de implementação). Opcionalmente, o revisor somente leitura também pode ser versionado no Git em `.agents/agents/code-reviewer.md` (com `tools:` restrito a leitura). Caso não haja ferramenta de subagente na interface atual, orientar o usuário a rodar o review em uma **nova conversa limpa** em modo somente leitura.
- Avaliar: aderência ao `SPEC.md`, aderência ao `AGENTS.md`, cobertura real dos testes críticos (se não passam por acidente) e qualidade/duplicação.
- Classificar cada achado em `BLOQUEANTE`, `IMPORTANTE` ou `SUGESTÃO` e NÃO editar nenhum arquivo — apenas reportar o veredicto.

### 4. `.agents/skills/entrega/SKILL.md` (`name: entrega`)
Workflow de encerramento de sessão em 5 gates sequenciais:
1. Rodar a suíte completa de testes + lint/build do `AGENTS.md` (exit code 0).
2. Conferir coerência entre `PLAN.md` e `.agents/state/tasks.json`.
3. Confirmar que não há item `BLOQUEANTE` em aberto do último review.
4. Garantir captura de aprendizados via `registrar-aprendizado` (quando houve decisão/bug relevante).
5. Atualizar `## Próxima sessão` no `PLAN.md`.

### 5. `.agents/skills/registrar-aprendizado/SKILL.md` (`name: registrar-aprendizado`)
Workflow para salvar em `.agents/knowledge/YYYY-MM-DD-<slug>.md` (seções concisas entre `## Bugs resolvidos`, `## Decisões de arquitetura`, `## Padrões adotados`, `## O que não funcionou`) e adicionar 1 linha em `.agents/knowledge/INDEX.md`.

Ao concluir, liste as skills criadas e mostre exemplos de prompts curtos para iniciar a Fase 1 do `PLAN.md`.
````

## 5. Checklist de Validação Humana
- [ ] As 4 skills estão em `.agents/skills/<nome>/SKILL.md` (com `SKILL.md` em maiúsculas)?
- [ ] A skill `implementar` exige confirmar a fase RED antes de implementar e só marca `passes: true` com evidência real?
- [ ] A skill `review` garante contexto limpo e `EnableWriteTools: false` (somente leitura)?
- [ ] `.agents/knowledge/INDEX.md` e `.agents/rules/memoria-local.md` existem e não dependem de APIs externas pagas?
- [ ] **Pronto para construir:** Em uma **nova conversa limpa**, execute a Fase 1 usando `/implementar Fase 1` (ou peça para implementar a Task 1.1 seguindo a skill `implementar`).
