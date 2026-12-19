# Guia de Atualização — Projetos que Já Aplicaram Versões Anteriores do Harness

Se você já estruturou um projeto (existente em produção ou novo) usando os prompts anteriores deste guia, **não precisa refazer nada do zero**. Os pilares principais (`SPEC.md`, `AGENTS.md`, `GEMINI.md`, `.agents/state/tasks.json` e `.agents/knowledge/`) continuam 100% válidos.

Este documento resume apenas os **ajustes pontuais** necessários para aderir às atualizações do Google Antigravity (`agy 1.5.7`–`1.5.31+`).

---

## 1. O que Precisa Atualizar (Por Artefato que Você Já Criou)

| O que você já tem no projeto | Precisa mudar? | O que fazer |
| :--- | :---: | :--- |
| **`AGENTS.md`, `SPEC.md`, `PLAN.md`, `tasks.json`, `.agents/knowledge/`** | Não | Nenhuma alteração estrutural necessária. |
| **Fluxo em produção na CLI `agy` (Trilha 01)** | **Sim (operacional)** | A CLI `agy 1.5.7+` agora inicia em **`Agent Mode: Auto`** por padrão. Ao rodar sessões de Discovery ou edições críticas em produção, configure `Agent Mode: Default` ou `Tool Permission: strict` em `/config` (ou use `--mode plan`). |
| **`.agents/rules/*.md` com `trigger: manual`** | **Só se usar a CLI `agy`** | `trigger: manual` (`@`-menção) só funciona no App/IDE. Se você também usa a CLI `agy`, altere para `glob`/`model_decision` ou mova a instrução para uma Skill em `.agents/skills/<nome>/SKILL.md` (acionável via `/nome`). |
| **`.agents/hooks/` (`PreToolUse`, `PostToolUse` e `Stop`)** | **Sim (segurança)** | 1. **`PreToolUse` (workspace é *fail-open* em `agy 1.5.30+`):** em erros, exit ≠ 0 ou omissão de `decision` em exit `0`, o hook libera a chamada (`"allow"`). Envolva scripts de proteção em `try/except` e retorne **exit `0`** com `{"decision": "deny", "reason": "..."}` em falha interna; retorne explicitamente `{"decision": "allow"}` no caminho feliz.<br>2. **`PostToolUse`:** `{}` mantém o output intacto; use `"overwriteResult"` quando precisar mascarar segredos/saídas.<br>3. **`Stop`:** confira `continuationActive` + `executionNum` e encerre imediatamente para **qualquer `terminationReason != "NO_TOOL_CALL"`** (em vez de checar apenas 4 valores fixos). |
| **`.agents/skills/implementar/SKILL.md` e `/review`** | Opcional | Se o projeto tem waves com muitas tasks paralelas, você pode adicionar menção a `run_workflow` (pipelines/fan-out em Python embutido) e `swarm` (`/teamwork`). Para o `/review`, agora também é possível versionar o revisor somente leitura em `.agents/agents/code-reviewer.md` (ou manter `define_subagent`/`invoke_subagent` com `EnableWriteTools: false`). |
| **`.agents/plugins/<nome>/` ou MCP** | **Sim (validação)** | Rode `agy plugin validate --strict .agents/plugins/<nome>` para validar schema, transportes legados (SSE) e UTF-8 BOM no Windows. Se quiser conectar um MCP simples no workspace sem criar um plugin completo, é possível usar `.agents/mcp_config.json`. Na CLI `agy`, inspecione via `/mcp` e `/plugin`. |

---

## 2. Prompt Pronto para Copiar — Migração Cirúrgica em Projeto Existente

Abra uma **nova conversa** na raiz do seu projeto já configurado e cole o prompt abaixo:

````markdown
Leia `AGENTS.md` e inspecione apenas os arquivos existentes dentro de `.agents/` (não altere nenhum código de aplicação, `SPEC.md`, `PLAN.md` ou `.agents/knowledge/`).

Quero atualizar a configuração de Harness deste projeto para aderir às práticas atuais do Google Antigravity (`agy 1.5.7`–`1.5.31+`).

FASE 1 — DIAGNÓSTICO (NÃO edite arquivos ainda):
Verifique apenas o que realmente existe neste projeto e liste o que precisa de ajuste:
1. **Rules (`.agents/rules/*.md`)**: há alguma rule usando `trigger: manual` que deveria ser convertida em `glob`/`model_decision` ou Skill (`/nome`) para funcionar também na CLI `agy`?
2. **Hooks (`.agents/hooks.json` e `.agents/hooks/*`)**:
   - Algum script `PreToolUse` de proteção pode falhar com exit code != 0, exceção não tratada ou `{}` (lembre que no workspace ele é **fail-open** e assume `"allow"` em exit `0` sem `decision`) em vez de capturar o erro e emitir explicitamente `{"decision": "deny", "reason": "..."}` com exit `0`?
   - Algum script `Stop` filtra apenas uma lista fixa de `terminationReason` em vez de encerrar para qualquer `terminationReason != "NO_TOOL_CALL"`, ou deixa de checar `continuationActive` + trava de `executionNum`?
3. **Skills e Agentes (`.agents/skills/implementar/SKILL.md`, `.agents/skills/review/SKILL.md`, `.agents/agents/`)**: vale adicionar nota opcional sobre `run_workflow` / `swarm` para waves paralelas ou versionar o revisor somente leitura em `.agents/agents/code-reviewer.md` mantendo `EnableWriteTools: false` no `define_subagent`/`invoke_subagent`?
4. **Plugins e MCP (`.agents/plugins/*`, `.agents/mcp_config.json`)**: se houver plugins locais, execute `agy plugin validate --strict <caminho>` e reporte qualquer erro/aviso encontrado (incluindo UTF-8 BOM no Windows ou transporte SSE legado).

Apresente o diagnóstico curto e aguarde minha aprovação antes de editar.

FASE 2 — APLICAÇÃO E TESTE (somente após minha aprovação):
- Aplique apenas os ajustes aprovados nos arquivos de `.agents/`.
- Se houver scripts em `.agents/hooks/`, teste os payloads simulados de `stdin` (`PreToolUse` com caso `"allow"` e caso `"deny"`, e `Stop` com `NO_TOOL_CALL` vs outro `terminationReason`) e mostre os outputs reais.
- Se houver plugins em `.agents/plugins/`, rode `agy plugin validate` novamente confirmando zero erros.
````

---

## 3. Checklist Rápido Pós-Atualização
- [ ] Na CLI `agy`, projetos em produção usam `Agent Mode: Default`, `Tool Permission: strict` ou `--mode plan` nas etapas sensíveis?
- [ ] Nenhuma rule essencial para uso via terminal depende de `trigger: manual`?
- [ ] Todos os hooks `PreToolUse` de proteção tratam exceções emitindo `{"decision": "deny"}` com exit `0` (já que hooks de workspace são *fail-open*), retornam `{"decision": "allow"}` explicitamente no caso normal e o `Stop` encerra para qualquer `terminationReason != "NO_TOOL_CALL"`?
- [ ] Plugins em `.agents/plugins/` passam limpos em `agy plugin validate --strict`?
