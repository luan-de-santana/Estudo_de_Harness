# Prompt 06 — Skills do Ciclo (`/implementar`, `/review`, `/entrega`, `/registrar-aprendizado`) e Memória Local

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (obrigatório — configura uma vez por projeto e reutiliza em todas as demandas seguintes).
- **Objetivo:** Criar as **Skills oficiais do Antigravity** em `.agents/skills/<nome>/SKILL.md` para automatizar o ciclo disciplinado de execução em produção (`TDD + tasks.json + Review isolado somente leitura + Entrega + Memória local em .agents/knowledge/`), substituindo slash commands/workflows antigos ou formatos de outras ferramentas.

## 2. Pré-requisitos e Sessão Recomendada
- Passos `01` a `05` concluídos (ou pelo menos `01` a `04` se quiser criar as skills antes da primeira demanda).
- **Sessão:** **Nova conversa** na raiz do projeto.
- **Nota Antigravity vs. Android Studio:**
  - Skills em `.agents/skills/<nome>/SKILL.md` funcionam por *progressive disclosure* (o Antigravity lê apenas `name` e `description` no início e carrega o corpo completo quando você pede ou invoca `/nome`).
  - As skills de orquestração usam as primitivas nativas do Antigravity (`define_subagent` / `invoke_subagent` com `EnableWriteTools: false` para o `code-reviewer`, ou opcionalmente um agente customizado versionado em `.agents/agents/code-reviewer.md`, podendo também usar `run_workflow` para revisões multiângulo/fan-out ou `swarm` para trabalho paralelo em quadro compartilhado). Se você estiver em uma sessão no Android Studio sem suporte a subagentes dinâmicos, a skill inclui fallback instruindo você a rodar o `/review` em uma **nova conversa limpa** em modo somente leitura.

## 3. Artefatos Antigravity Envolvidos
- `.agents/skills/implementar/SKILL.md`
- `.agents/skills/review/SKILL.md`
- `.agents/skills/entrega/SKILL.md`
- `.agents/skills/registrar-aprendizado/SKILL.md`
- `.agents/knowledge/INDEX.md` (índice compacto de aprendizados entre sessões)
- `.agents/rules/memoria-local.md` (`trigger: always_on` curto lembrando o agente de consultar `.agents/knowledge/INDEX.md` antes de investigar bugs ou propor mudanças arquiteturais).

## 4. Prompt Pronto para Copiar

````markdown
Leia `AGENTS.md`, `SPEC.md` e `PLAN.md` (se já existir).

Crie a camada de Skills operacionais e memória local baseada 100% em arquivos do repositório, seguindo estritamente o modelo oficial do Google Antigravity:
- Todas as skills e comandos reutilizáveis devem ficar exclusivamente em `.agents/skills/<nome-da-skill>/SKILL.md` (com `SKILL.md` em MAIÚSCULAS) — não crie pastas legadas de workflows.
- Em cada `SKILL.md`, o frontmatter YAML deve conter apenas `name` (minúsculas e hífens, <= 64 chars) e `description` em terceira pessoa com triggers explícitos de quando usar e quando NÃO usar (evitando under-triggering).
- Mantenha cada `SKILL.md` objetivo e abaixo de 150 linhas.

Crie os seguintes artefatos:

### 1. `.agents/knowledge/INDEX.md` e `.agents/rules/memoria-local.md`
- Em `.agents/knowledge/INDEX.md`: crie um índice tabular vazio pronto para crescer (`Data | Arquivo | Módulo/Área | Categoria | Resumo em 1 linha`) explicando as 4 categorias permitidas (`bug`, `decision`, `pattern`, `failure`).
- Em `.agents/rules/memoria-local.md`: crie uma rule com frontmatter `trigger: always_on` de no máximo 15 linhas instruindo: antes de corrigir bugs, refatorar ou tomar decisões arquiteturais, ler `.agents/knowledge/INDEX.md` (e abrir apenas os arquivos `.md` relevantes) e, no encerramento, registrar novos aprendizados relevantes.

### 2. `.agents/skills/implementar/SKILL.md` (`name: implementar`)
Workflow obrigatório ao pedir para implementar uma task ou fase do `PLAN.md`:
1. Ler `AGENTS.md`, `.agents/knowledge/INDEX.md`, `.agents/knowledge/dependency-map.md`, `PLAN.md` e `.agents/state/tasks.json`.
2. Localizar a task/fase pedida e checar se dependências já têm `"passes": true`.
3. Se o risco for `MÉDIO` ou `ALTO` no `dependency-map.md`, listar todos os chamadores afetados antes de editar.
4. Executar **Red → Green → Refactor**:
   - Escrever os testes críticos da task primeiro (RED) e rodar o comando de teste para **confirmar que falham** pelo motivo esperado.
   - Implementar o mínimo necessário para os testes passarem (GREEN) sem editar módulos fora do escopo.
   - Refatorar mantendo todos os testes passando.
5. Atualizar `.agents/state/tasks.json` (`"status": "done"`, `"passes": true`, `"evidence": "<comando rodado + resumo real da saída>"`) e marcar o checkbox no `PLAN.md`.
6. Acionar obrigatoriamente a verificação da skill `review` em contexto isolado antes de declarar a fase concluída.

### 3. `.agents/skills/review/SKILL.md` (`name: review`)
Workflow Builder-Validator em contexto limpo e somente leitura:
- Instruir o agente principal a despachar um subagente revisor isolado usando `define_subagent` + `invoke_subagent` (com `EnableWriteTools: false`, passando apenas `SPEC.md`, `AGENTS.md`, `PLAN.md`, `dependency-map.md` e o diff/arquivos alterados — sem o histórico da implementação). Opcionalmente, você também pode versionar o revisor somente leitura em `.agents/agents/code-reviewer.md` (restringindo `tools:` a leitura). Caso o ambiente atual não tenha ferramenta de subagente, orientar explicitamente o usuário a abrir uma **nova conversa limpa** para executar o review sem modificar arquivos.
- Classificar cada achado em:
  - `BLOQUEANTE`: quebra produção, viola restrição crítica, falha teste ou falta contrato.
  - `IMPORTANTE`: edge case sem tratamento, violação de convenção ou acoplamento indevido.
  - `SUGESTÃO`: melhoria não urgente (registrar para backlog).
- Nunca corrigir código durante o review — apenas reportar o veredicto.

### 4. `.agents/skills/entrega/SKILL.md` (`name: entrega`)
Workflow de encerramento de sessão em 5 gates sequenciais (não avançar se um gate falhar):
1. Rodar a suíte completa/relevante definida no `AGENTS.md` e confirmar exit code 0.
2. Conferir coerência entre checkboxes do `PLAN.md` e `.agents/state/tasks.json` (`passes: true` só com evidência).
3. Verificar se existe algum item `BLOQUEANTE` pendente do último review.
4. Garantir que aprendizados da sessão foram registrados via `registrar-aprendizado` (se aplicável).
5. Atualizar a seção `## Próxima sessão` no `PLAN.md` (concluído, pendente, bloqueios e decisões em aberto).

### 5. `.agents/skills/registrar-aprendizado/SKILL.md` (`name: registrar-aprendizado`)
Workflow para capturar conhecimento durável sem depender de API externa:
- Quando houver bug resolvido, decisão arquitetural, padrão novo adotado ou tentativa que falhou, criar `.agents/knowledge/YYYY-MM-DD-<slug>.md` com até 4 seções concisas (`## Bugs resolvidos`, `## Decisões de arquitetura`, `## Padrões adotados`, `## O que não funcionou` — omitir seções vazias) e adicionar 1 linha no `.agents/knowledge/INDEX.md`.

Ao final, liste todas as skills criadas e dê um exemplo real de comando/frase para acionar cada uma no chat do Antigravity.
````

## 5. Checklist de Validação Humana
- [ ] Todas as 4 pastas em `.agents/skills/<nome>/SKILL.md` usam `SKILL.md` exatamente em maiúsculas?
- [ ] Cada `SKILL.md` tem `name` e `description` claros com exemplos de trigger e condição de quando NÃO usar?
- [ ] A skill `review` bloqueia edições (`EnableWriteTools: false` / modo somente leitura) e exige referência a `SPEC.md`, `AGENTS.md` e `PLAN.md`?
- [ ] `.agents/knowledge/INDEX.md` e `.agents/rules/memoria-local.md` foram criados sem depender de API externa nem scripts pesados?
- [ ] **Teste rápido:** Em uma nova conversa, pergunte *"Quais skills de projeto estão disponíveis aqui?"* e confirme que o Antigravity lista `implementar`, `review`, `entrega` e `registrar-aprendizado`.
