# Prompt 07 [Opcional] — Hooks Determinísticos no Windows (`.agents/hooks.json`)

## 1. Objetivo e Camada
- **Camada:** Avançado Opcional (use quando quiser **enforcement determinístico** que não dependa da boa vontade do modelo).
- **Objetivo:** Configurar `.agents/hooks.json` com scripts portáveis para **Windows** (`cmd /c`) protegendo arquivos sensíveis e módulos de risco `ALTO`, rodando checagens rápidas pós-edição e validando testes antes de o agente encerrar.

## 2. Pré-requisitos e Sessão Recomendada
- Núcleo Essencial (`01` a `06`) configurado.
- Ter **Python** ou **Node.js** disponível no `PATH` do Windows (ou usar PowerShell) para executar os scripts dos hooks — **nunca** use scripts bash `.sh` com `jq`/`chmod +x` no Windows.
- **Compatibilidade IDE:** `.agents/hooks.json` é executado pelo runtime completo do **Antigravity (IDE / App 2.0 / CLI `agy`)**. Em *Restricted Mode*, hooks de workspace ficam bloqueados até você aprovar a confiança na pasta do projeto. Se você também abre o projeto no Android Studio (ex.: Kotlin), os hooks simplesmente ficam inativos fora do runtime Antigravity sem atrapalhar o Gradle/IDE.
- **Sessão:** Nova conversa na raiz do projeto.

## 3. Artefatos Antigravity Envolvidos
- `.agents/hooks.json` (contrato oficial em `camelCase`, apenas `"type": "command"`).
- `.agents/hooks/` (scripts portáveis em Python, Node ou PowerShell; lembre que o diretório de trabalho ao rodar um hook é a própria pasta `.agents/` onde está o `hooks.json`).
- Referência oficial dos eventos suportados no Antigravity:
  - `PreToolUse` / `PostToolUse` (agrupados com `matcher` + `hooks`)
  - `SessionStart`, `PreInvocation`, `PostInvocation`, `Stop` (listas diretas de handlers)

## 4. Prompt Pronto para Copiar

````markdown
Leia `AGENTS.md`, `.agents/knowledge/dependency-map.md` e `.agents/state/tasks.json`.

Configure hooks determinísticos para este projeto no modelo oficial do Google Antigravity para **Windows** (`cmd /c`).

REGRAS TÉCNICAS OBRIGATÓRIAS DO ANTIGRAVITY:
1. Crie um único arquivo `.agents/hooks.json` (onde cada chave de nível raiz é o nome do hook — sem envolver em `"hooks": {}` — e dentro de cada hook vão os eventos `SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop`) e coloque os scripts auxiliares em `.agents/hooks/`.
2. Detecte qual runtime está disponível na máquina (`python`, `node` ou `powershell`) e escreva os scripts nessa linguagem de forma 100% compatível com Windows (NÃO use scripts `.sh` bash nem dependa de `jq`).
3. Lembre-se de que o working directory da execução do hook é a pasta que contém `hooks.json` (`.agents/`), portanto ajuste os caminhos relativos corretamente (ex.: `python ./hooks/check_secrets.py`).
4. Todos os payloads JSON em `stdin` e `stdout` usam chaves em `camelCase` conforme contrato do Antigravity:
   - Apenas `"type": "command"` é suportado.
   - `PreToolUse` e `PostToolUse` usam estrutura agrupada `{ "matcher": "...", "hooks": [...] }`.
   - `SessionStart`, `PreInvocation`, `PostInvocation` e `Stop` usam lista direta de handlers (sem `matcher`).
   - Em `PreToolUse`, hooks de usuário/workspace são **fail-open** em erros (exit ≠ 0, binário ausente, timeout ou JSON inválido) e assumem `"allow"` quando `decision` é omitida em exit `0` (`agy 1.5.30+`; apenas hooks organizacionais/sandbox são *fail-closed*): leia `toolCall.name` e `toolCall.args` do `stdin`, retorne sempre `{"decision": "allow" | "deny" | "ask" | "force_ask" | "auto_approve" | "deny_unless_prior_grant", "reason": "..."}` (opcionalmente usando `"overwrite": {...}` para sanitizar argumentos em `toolCall.args`; note que `auto_approve` não sobrescreve bloqueios de sandbox/admin) e **envolva os scripts de segurança em `try/except`** para, em caso de erro interno, sair com **exit code `0`** emitindo explicitamente `{"decision": "deny", "reason": "..."}`.
   - Em `PostToolUse`, retorne `{}` em `stdout` para manter a saída original intacta (erros/avisos vão para `stderr`/log) ou `{"overwriteResult": "..."}` quando precisar mascarar/substituir o output da ferramenta antes que o modelo o leia.
   - Em `SessionStart`, retorne o envelope aninhado exato `{"injectSteps": [{"systemMessage": {"systemMessage": "..."}}]}`.
   - Em `Stop`, leia `terminationReason`, `executionNum` e `continuationActive`: encerre imediatamente para **qualquer `terminationReason` diferente de `"NO_TOOL_CALL"`** (como `"USER_CANCELED"`, `"ERROR"`, `"MAX_INVOCATIONS"`, `"MAX_FORCED_INVOCATIONS"`, `"MAX_TOKEN_BUDGET_EXCEEDED"`, `"TERMINAL_STEP_TYPE"`, etc.) e garanta proteção anti-loop (ex.: se `executionNum > 2` ou `continuationActive` indicar ciclo repetido, permita encerrar). Para continuar quando testes falharem em `"NO_TOOL_CALL"`, retorne `{"decision": "continue", "reason": "..."}`.

Crie e configure estes hooks adequados à stack real do projeto (ajuste o `matcher` de edição para cobrir os nomes de step ativos na superfície em uso, ex.: `edit_file|write_file|write_to_file|replace_file_content`):
1. **`protect-sensitive-files` (`PreToolUse`, matcher `"*"`)**:
   - Bloqueia (`"decision": "deny"`) leitura/escrita em arquivos sensíveis (`.env`, `.env.*`, `*.pem`, `*.key`, `*.jks`, `*.keystore`, `credentials*.json`) e comandos destrutivos de shell (`rm -rf`, `git push --force`, `reset --hard`, drop de banco).
2. **`guard-critical-modules` (`PreToolUse`, matcher `"edit_file|write_file|write_to_file|replace_file_content|run_command"`)**:
   - Se o caminho alvo corresponder aos módulos classificados como risco `ALTO` em `.agents/knowledge/dependency-map.md`, retorna `"decision": "ask"` com motivo citando o risco e quantos dependentes existem.
3. **`post-edit-verify` (`PostToolUse`, matcher `"edit_file|write_file|write_to_file|replace_file_content"`)**:
   - Roda o linter/checagem rápida ou teste unitário rápido da stack definida no `AGENTS.md` (se existir e for rápido; com timeout curto) e retorna `{}`.
4. **`stop-test-gate` (`Stop`)**:
   - Somente quando `terminationReason === "NO_TOOL_CALL"` (e respeitando `continuationActive` + trava de `executionNum`), verifica se houve edição de código na sessão e roda os testes rápidos/críticos configurados no `AGENTS.md`; se falharem, retorna `{"decision": "continue", "reason": "..."}` com a falha resumida.
5. **`knowledge-reminder` (`SessionStart`)**:
   - Retorna `{"injectSteps": [{"systemMessage": {"systemMessage": "Consulte .agents/knowledge/INDEX.md, dependency-map.md e .agents/state/tasks.json antes de editar código."}}]}`.

Ao terminar:
- Teste cada script localmente simulando o JSON de `stdin` esperado pelo Antigravity (inclusive um caso de bloqueio `"deny"`/`"ask"` e um caso `"allow"`).
- Mostre os comandos de teste executados e seus outputs reais.
````

## 5. Checklist de Validação Humana
- [ ] Todos os scripts em `.agents/hooks/` funcionam no Windows sem depender de Bash/WSL/`jq`?
- [ ] O `.agents/hooks.json` usa nomes de eventos válidos (`SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop`) e chaves `camelCase`?
- [ ] Os scripts `PreToolUse` retornam explicitamente `{"decision": "allow"}` no caminho feliz, tratam exceções internas emitindo `{"decision": "deny"}` com exit `0` (já que hooks de workspace são *fail-open*) e bloqueiam segredos nos testes com JSON simulado?
- [ ] O hook de `Stop` encerra para qualquer `terminationReason != "NO_TOOL_CALL"` e possui trava anti-loop (`executionNum` / `continuationActive`) para não travar a sessão em ciclo infinito?
