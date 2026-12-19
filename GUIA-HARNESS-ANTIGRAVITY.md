# Guia Completo de Harness no Google Antigravity

Este guia adapta e atualiza práticas modernas de engenharia de contexto e Harness (originalmente difundidas para Claude Code e OpenCode) para o **modelo nativo de artefatos do Google Antigravity** (IDE, App 2.0, CLI `agy` e fluxo em **Android Studio / Kotlin**), rodando em **Windows** e usando **memória 100% baseada em arquivos locais no repositório**.

---

## 1. O que Continua Essencial vs. O que Mudou (Abordagem Tradicional → Antigravity + 2026)

### O que permanece idêntico e indispensável
- **Contexto vence tamanho de modelo:** Modelos erram ou quebram produção porque estão "cegos" para dependências, decisões passadas e restrições de negócio.
- **Duas trilhas opostas:** Projetos **em produção** começam por **exclusão de ruído, descoberta e travas de risco**; projetos **novos** começam por **especificação testável, convenções, plano e scaffold neutro**.
- **Rules orientam; Hooks e Testes garantem:** Instruções em Markdown reduzem erro por probabilidade; testes executáveis e hooks de bloqueio garantem cumprimento determinístico.
- **Isolamento de contexto (Builder-Validator):** Quem planeja não executa na mesma conversa; quem implementa não aprova o próprio código. O revisor entra em contexto limpo e somente leitura.

### O que foi atualizado com base no Antigravity e nas práticas de 2026
1. **Adeus `.claude/` e `.opencode/` → Olá `.agents/` e `AGENTS.md`:**
   - O Antigravity descobre customizações automaticamente em **`.agents/`** na raiz do projeto (e `AGENTS.md` / `GEMINI.md` hierárquicos).
   - Pastas antigas `.agents/workflows/` em Markdown estão **deprecadas**; workflows reutilizáveis e slash commands vivem em **`.agents/skills/<nome>/SKILL.md`**. Para orquestrações programáticas em paralelo/estágios, use a primitiva dinâmica **`run_workflow`** (Python embutido, `agy 1.5.9+`).
2. **`AGENTS.md` enxuto (Estudo ETH Zurich 2026 — Gloaguen et al.):**
   - Pesquisas de 2026 mostraram que `AGENTS.md` gigantes, autogerados ou cheios de árvores de diretórios óbvias aumentam consumo de tokens em >20% e reduzem a taxa de sucesso (~3%).
   - Regra atual: coloque no `AGENTS.md` **apenas o que não é inferível lendo o código** (comandos exatos de build/teste/lint, restrições críticas, armadilhas e decisões arquiteturais com o "porquê").
3. **Plano humano + Contrato JSON (Anthropic 2026):**
   - Além do `PLAN.md` legível para humanos, mantemos **`.agents/state/tasks.json`** com `"passes": false` por padrão e evidência de execução, evitando que o agente marque tarefas como concluídas sem prova real entre sessões.
4. **Memória entre sessões sem API paga externa:**
   - Em vez de depender de `sqlite-vec` + `@xenova/transformers` + `@anthropic-ai/sdk` a cada `Stop`, usamos **`.agents/knowledge/`** com `INDEX.md` compacto + registros datados `YYYY-MM-DD-<topico>.md` em 4 categorias (*Bugs resolvidos*, *Decisões de arquitetura*, *Padrões adotados*, *O que não funcionou*).
5. **Hooks compatíveis com Windows (`cmd /c`):**
   - O Antigravity executa hooks no Windows via `cmd /c` usando um único **`.agents/hooks.json`** com payload JSON em `camelCase` (`toolCall`, `decision`, `injectSteps`), e não suporta `#!/bin/bash` nativo nem os eventos `UserPromptSubmit`/`SubagentStop`. Os hooks opcionais deste guia usam Python/Node/PowerShell.

---

## 2. Tabela Oficial de Tradução de Artefatos

| Conceito | Abordagem Tradicional (Claude / OpenCode) | No Modelo Oficial do Antigravity (Windows) |
| :--- | :--- | :--- |
| **System Prompt do Projeto** | `CLAUDE.md` | `AGENTS.md` (padrão universal recomendado) ou `GEMINI.md` — sem frontmatter YAML; máx. `24 KB`/arquivo; orçamento agregado `20.000` tokens. |
| **Exclusão de Contexto** | `.claudeignore` + `.gitignore` | `.gitignore` + `.aiexclude` (Android Studio / Gemini) + `.geminiignore`. *Nota: segredos nunca devem depender só de ignore.* |
| **Regras Modulares por Escopo** | `.claude/rules/*.md` com `paths:` | `.agents/rules/*.md` com frontmatter YAML obrigatório: `trigger: always_on \| model_decision \| glob \| manual`, `description:` e `globs:` (em `snake_case`). *Nota: `trigger: manual` (`@`-menção) só funciona no App/IDE, não na CLI `agy`.* |
| **Skills e Slash Commands** | `.claude/skills/<nome>/SKILL.md` / `.opencode/commands/` | `.agents/skills/<nome>/SKILL.md` (progressive disclosure: carrega só `name` e `description` no início; aciona como `/nome` ou automático). |
| **Plano e Progresso** | `PLAN.md` com checkboxes | `PLAN.md` (Sprints → Fases/Waves → Tasks TDD) + `.agents/state/tasks.json` (estado de máquina com `"passes": false`). |
| **Subagentes Especializados** | `.claude/agents/*.md` com `hooks:` | `.agents/agents/<nome>.md` (ou `<nome>/agent.md`, agentes/subagentes versionados no Git), `define_subagent` e `invoke_subagent` (delegações pontuais; `EnableWriteTools: false` para revisor), **`run_workflow`** (fan-out/waves/pipelines em Python) e **`swarm`** (`/teamwork`, quadro compartilhado). |
| **Hooks Determinísticos** | `.claude/settings.json` + `.sh` | `.agents/hooks.json` (`type: "command"`, eventos `SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop`) + scripts Windows (`PreToolUse` de workspace é **fail-open** em erros e assume `"allow"` se `decision` for omitida em exit `0`; apenas hooks organizacionais/sandbox são *fail-closed*; `PostToolUse` suporta `overwriteResult`). |
| **MCP do Projeto** | `.claude/settings.json` / `.mcp/` | `~/.gemini/config/mcp_config.json` (global), `.agents/mcp_config.json` (workspace direto) ou `.agents/plugins/<nome>/plugin.json` + `mcp_config.json` (`stdio` ou `Streamable HTTP`; valide com `agy plugin validate --strict` e inspecione via `/mcp` e `/plugin` na CLI). |
| **Memória Entre Sessões** | `.claude/rag.db` + `summarize.ts` | `.agents/knowledge/INDEX.md` + `YYYY-MM-DD-<topico>.md` + `dependency-map.md` (100% Markdown local no Git). |

---

## 3. Antigravity IDE / App / CLI vs. Android Studio (Kotlin)

- **Funciona em ambos (portabilidade total):** `SPEC.md`, `AGENTS.md`, `GEMINI.md`, `.aiexclude`, `.gitignore`, `PLAN.md`, `.agents/state/tasks.json`, `.agents/rules/*.md`, `.agents/skills/*/SKILL.md` e `.agents/knowledge/`.
- **Específico do runtime completo do Antigravity (IDE / App 2.0 / CLI `agy`):** `.agents/hooks.json` (inativo em *Restricted Mode*), `.agents/agents/*.md`, `define_subagent`/`invoke_subagent`, `run_workflow`, `swarm` e `/browser`. Se você edita um app Kotlin no Android Studio, mantenha o repositório aberto também no Antigravity IDE/App/CLI quando quiser rodar orquestração multiagente ou hooks automáticos — os arquivos versionados na pasta do projeto servem aos dois ambientes sem conflito.
- **Uso conjunto com OpenCode (ex.: Android Studio + DeepSeek / outras APIs):** o OpenCode já lê `AGENTS.md` e `.agents/skills/*/SKILL.md` nativamente, mas ignora `.aiexclude`, `.agents/hooks.json` e o frontmatter de `.agents/rules/*.md`. Para reutilizar o Harness no OpenCode com segurança, execute o anexo opcional [ANEXO-OPENCODE.md](ANEXO-OPENCODE.md) após concluir o núcleo do projeto.
- **Uso conjunto com Claude Code (alternativa / *fallback* sem refazer o Harness):** o Claude Code usa `CLAUDE.md`, `.claude/rules/`, `.claude/skills/` e `.claude/settings.json`, ignorando `.aiexclude` e `.agents/hooks.json`. Para reaproveitar o mesmo Harness sem duplicar conteúdo (mantendo `AGENTS.md` e `.agents/` como fonte única de verdade), execute o anexo opcional [ANEXO-CLAUDE-CODE.md](ANEXO-CLAUDE-CODE.md) após concluir o núcleo do projeto.

---

## 4. Regras de Ouro de Operação no Chat

1. **Uma sessão por papel:** Não misture ideação/planejamento com implementação, nem implementação com code review. Os prompts indicam quando abrir uma **conversa nova (contexto limpo)**.
2. **Agnóstico de linguagem até a conversa:** Nenhum prompt abaixo fixa Java, Kotlin, Python ou JavaScript. Em projetos existentes, o agente descobre a stack real; em projetos novos, o Prompt 01 conduz uma entrevista para decidir a stack com você antes de gerar qualquer artefato.
3. **Não avance sem validar:** Todo arquivo de prompt termina com um **Checklist de Validação Humana**. Corrigir um erro no `SPEC.md` ou no `PLAN.md` custa segundos; corrigir depois de 15 arquivos gerados custa horas.
4. **Abordagem Modular em Camadas:**
   - **Núcleo Essencial:** Execute sempre na ordem exata (`01` → `06` em existentes; `01` → `05` em novos).
   - **Camada Avançada Opcional:** Use os prompts `opcional-*` (Hooks Windows, MCP/Plugins, UI/Visual) apenas quando a complexidade do projeto justificar.
5. **Trava de Segurança na CLI em Produção (`agy 1.5.7+`):**
   - A CLI `agy` inicia por padrão em **`Agent Mode: Auto`** (inclusive com `-p`). Em projetos em produção, configure `Agent Mode: Default` ou `Tool Permission: strict` via `/config` (ou use `--mode plan`) durante Discovery e alterações de risco alto.

---

## 5. Qual Pasta Usar?

- **Já tenho um sistema em produção (sem `SPEC.md`, `AGENTS.md` ou `GEMINI.md`):**
  Comece por [01-projetos-existentes-producao/00-visao-geral-e-ordem.md](01-projetos-existentes-producao/00-visao-geral-e-ordem.md).
- **Vou criar um projeto novo do zero:**
  Comece por [02-projetos-novos/00-visao-geral-e-ordem.md](02-projetos-novos/00-visao-geral-e-ordem.md).
