# Prompt 06 [Opcional] — Hooks Determinísticos no Windows (`.agents/hooks.json`)

## 1. Objetivo e Camada
- **Camada:** Avançado Opcional (use quando quiser garantias mecânicas locais para lint, testes rápidos, proteção de segredos e gate antes de encerrar a sessão).
- **Objetivo:** Configurar `.agents/hooks.json` e scripts portáveis para **Windows** (`cmd /c`) executando checagens automáticas pós-edição e impedindo encerramento enquanto testes ou tasks da fase falharem.

## 2. Pré-requisitos e Sessão Recomendada
- Núcleo Essencial (`01` a `05`) concluído (Scaffold + Skills prontos).
- Ter **Python**, **Node.js** ou PowerShell disponível no `PATH` do Windows para os scripts auxiliares.
- **Compatibilidade IDE:** `.agents/hooks.json` roda nativamente no **Antigravity (IDE / App 2.0 / CLI `agy`)**. Em *Restricted Mode*, hooks de workspace ficam bloqueados até você aprovar a confiança na pasta do projeto. Se você também abrir o projeto no Android Studio, os hooks não atrapalham o build nem o Gradle.
- **Sessão:** Nova conversa na raiz do projeto.

## 3. Artefatos Antigravity Envolvidos
- `.agents/hooks.json` (chaves em `camelCase`, apenas `"type": "command"`).
- `.agents/hooks/` (scripts portáveis em Python/Node/PowerShell; lembre que o diretório de execução é `.agents/`).

## 4. Prompt Pronto para Copiar

````markdown
Leia `AGENTS.md`, `PLAN.md` e `.agents/state/tasks.json`.

Configure hooks determinísticos para este projeto novo no modelo oficial do Google Antigravity para **Windows** (`cmd /c`).

REGRAS TÉCNICAS OBRIGATÓRIAS DO ANTIGRAVITY:
1. Crie um único `.agents/hooks.json` (onde cada chave de nível raiz é o nome do hook — sem envolver em `"hooks": {}` — contendo os eventos suportados) e salve os scripts auxiliares em `.agents/hooks/`.
2. Detecte qual runtime está disponível na máquina (`python`, `node` ou `powershell`) e escreva os scripts nessa linguagem de forma 100% compatível com Windows (NÃO use scripts `.sh` bash nem dependa de `jq`).
3. Considere que o working directory ao executar cada comando é a pasta que contém `hooks.json` (`.agents/`).
4. Respeite o contrato JSON `camelCase` do Antigravity:
   - Apenas `"type": "command"` é suportado.
   - `PreToolUse` e `PostToolUse` usam `{ "matcher": "...", "hooks": [...] }`.
   - `SessionStart`, `PreInvocation`, `PostInvocation` e `Stop` usam lista direta de handlers.
   - Em `PreToolUse`, hooks de usuário/workspace são **fail-open** em erros (exit ≠ 0, binário ausente, timeout ou JSON inválido) e assumem `"allow"` quando `decision` é omitida em exit `0` (`agy 1.5.30+`; apenas hooks organizacionais/sandbox são *fail-closed*): leia `toolCall.name` e `toolCall.args` do `stdin`, retorne sempre `{"decision": "allow" | "deny" | "ask" | "force_ask" | "auto_approve" | "deny_unless_prior_grant", "reason": "..."}` (opcionalmente usando `"overwrite": {...}` para sanitizar argumentos em `toolCall.args`; note que `auto_approve` não sobrescreve bloqueios de sandbox/admin) e **envolva os scripts de segurança em `try/except`** para, em caso de erro interno, sair com **exit code `0`** emitindo explicitamente `{"decision": "deny", "reason": "..."}`.
   - Em `PostToolUse`, retorne `{}` em `stdout` para manter a saída original intacta ou `{"overwriteResult": "..."}` quando precisar mascarar/substituir o output da ferramenta antes que o modelo o leia.
   - Em `SessionStart`, retorne o envelope aninhado exato `{"injectSteps": [{"systemMessage": {"systemMessage": "..."}}]}`.
   - Em `Stop`, leia `terminationReason`, `executionNum` e `continuationActive`: encerre imediatamente para **qualquer `terminationReason` diferente de `"NO_TOOL_CALL"`** (como `"USER_CANCELED"`, `"ERROR"`, `"MAX_INVOCATIONS"`, `"MAX_FORCED_INVOCATIONS"`, `"MAX_TOKEN_BUDGET_EXCEEDED"`, `"TERMINAL_STEP_TYPE"`, etc.) e inclua trava anti-loop (se `executionNum > 2` ou `continuationActive` indicar ciclo repetido, permita encerrar). Se testes falharem em `"NO_TOOL_CALL"`, retorne `{"decision": "continue", "reason": "..."}`.

Configure os seguintes hooks adequados à stack real definida no `AGENTS.md` (ajuste o `matcher` de edição para cobrir os nomes de step ativos na superfície em uso, ex.: `edit_file|write_file|write_to_file|replace_file_content`):
1. **`protect-secrets-and-git` (`PreToolUse`, matcher `"*"`)**:
   - Bloqueia (`"decision": "deny"`) leitura/edição de `.env`, `.env.*`, `*.pem`, `*.key`, `*.jks`, `credentials*.json` e comandos destrutivos (`rm -rf`, `git push --force`, `reset --hard`).
2. **`post-edit-lint-and-fast-test` (`PostToolUse`, matcher `"edit_file|write_file|write_to_file|replace_file_content"`)**:
   - Roda o linter/typecheck rápido ou testes unitários rápidos da stack configurada no `AGENTS.md` (com timeout curto para não travar o fluxo) e retorna `{}`.
3. **`stop-quality-gate` (`Stop`)**:
   - Somente quando `terminationReason === "NO_TOOL_CALL"` (e respeitando `continuationActive` + trava de `executionNum`), roda a suíte de testes definida no `AGENTS.md` (se houver código alterado) e verifica se alguma task em `.agents/state/tasks.json` foi marcada como `"done"` sem `"evidence"`; se falhar, retorna `{"decision": "continue", "reason": "..."}` explicando o que falta corrigir.
4. **`session-context-pointer` (`SessionStart`)**:
   - Retorna `{"injectSteps": [{"systemMessage": {"systemMessage": "Consulte .agents/knowledge/INDEX.md e .agents/state/tasks.json antes de implementar."}}]}`.

Ao concluir:
- Teste todos os scripts simulando os JSONs de `stdin` do Antigravity (incluindo um caso de bloqueio `"deny"` e um de liberação `"allow"`).
- Mostre os comandos executados e os outputs reais obtidos.
````

## 5. Checklist de Validação Humana
- [ ] Todos os scripts em `.agents/hooks/` rodam nativamente no Windows sem exigir Bash/WSL/`jq`?
- [ ] O `.agents/hooks.json` usa os eventos oficiais (`SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop`) e payloads `camelCase`?
- [ ] Os testes simulados comprovaram retorno explícito de `{"decision": "allow"}` em edição normal, tratamento de falha interna emitindo `{"decision": "deny"}` com exit `0` (já que hooks de workspace são *fail-closed* apenas no plano organizacional/sandbox) e bloqueio de segredos com `"deny"`?
- [ ] O `Stop` hook possui trava anti-loop (`executionNum` / `continuationActive`) e encerra para qualquer `terminationReason != "NO_TOOL_CALL"`?
