# Trilha 02 — Projetos Novos (Do Zero)

Esta pasta contém os prompts na **ordem exata** para estruturar um Harness de alta aderência no modelo **Google Antigravity** em um projeto novo, mantendo a escolha de linguagem e stack aberta para decisão durante a conversa inicial.

Consulte também o [Guia Geral](../GUIA-HARNESS-ANTIGRAVITY.md) para entender o mapeamento completo dos artefatos.

---

## Ordem de Execução

```text
NÚCLEO ESSENCIAL (execute sempre nesta ordem)
  01. Ideação, Escolha de Stack na Conversa & SPEC.md (modo entrevista — sem código)
   ↓
  02. AGENTS.md Enxuto, Exclusões (.gitignore/.aiexclude/.geminiignore) & Rules (.agents/rules/*.md)
   ↓  [abrir nova conversa]
  03. PLAN.md (Sprints/Fases/Waves/TDD) + .agents/state/tasks.json
   ↓  [abrir nova conversa]
  04. Scaffold Neutro + 1º Smoke Test Passando (zero regra de negócio)
   ↓  [abrir nova conversa]
  05. Skills do Ciclo (/implementar, /review, /entrega, /registrar-aprendizado), Subagentes & Memória Local

CAMADA AVANÇADA OPCIONAL (use conforme necessidade do projeto)
  06. Hooks Determinísticos no Windows (.agents/hooks.json)
  07. Servidores MCP & Plugins (.agents/plugins/ ou mcp_config.json)
  08. Direção Estética & Validação Visual de UI (para apps web/mobile)
  Anexo. Integração com OpenCode (opencode.json a partir do Harness pronto)
  Anexo. Integração com Claude Code (CLAUDE.md + .claude/ a partir do Harness pronto)
```

---

## Índice dos Prompts

| Ordem | Arquivo | Camada | Sessão Recomendada | O que entrega |
| :---: | :--- | :--- | :--- | :--- |
| `01` | [01-ideacao-stack-e-spec.md](01-ideacao-stack-e-spec.md) | Núcleo | Sessão inicial (planejamento) | Entrevista guiada + decisão de stack + `SPEC.md` testável |
| `02` | [02-contexto-exclusoes-e-rules.md](02-contexto-exclusoes-e-rules.md) | Núcleo | Mesma ou nova conversa | `AGENTS.md` enxuto + `.gitignore`/`.aiexclude`/`.geminiignore` + `.agents/rules/*.md` |
| `03` | [03-plano-tdd-e-estado-json.md](03-plano-tdd-e-estado-json.md) | Núcleo | **Nova conversa** (planejamento) | `PLAN.md` em fases/waves + `.agents/state/tasks.json` |
| `04` | [04-scaffold-neutro-e-smoke-test.md](04-scaffold-neutro-e-smoke-test.md) | Núcleo | **Nova conversa** | Estrutura inicial, dependências, entrypoint mínimo e 1º smoke test verde |
| `05` | [05-skills-subagentes-e-memoria.md](05-skills-subagentes-e-memoria.md) | Núcleo | **Nova conversa** | `.agents/skills/` (`/implementar`, `/review`, `/entrega`, `/registrar-aprendizado`) + `.agents/knowledge/INDEX.md` |
| `06` | [06-opcional-hooks-windows.md](06-opcional-hooks-windows.md) | Avançado | Nova conversa | `.agents/hooks.json` + scripts Windows (`PreToolUse`, `PostToolUse`, `Stop`, `PreInvocation`) |
| `07` | [07-opcional-mcp-e-plugins.md](07-opcional-mcp-e-plugins.md) | Avançado | Nova conversa | `.agents/plugins/<nome>/` ou `mcp_config.json` |
| `08` | [08-opcional-direcao-e-validacao-ui.md](08-opcional-direcao-e-validacao-ui.md) | Avançado | Nova conversa | Direção estética aprovada + verificação visual contínua |
| `Anexo` | [ANEXO-OPENCODE.md](../ANEXO-OPENCODE.md) | Opcional | Nova conversa | `opencode.json` gerado a partir do `.aiexclude`, `.agents/rules/` e `AGENTS.md` |
| `Anexo` | [ANEXO-CLAUDE-CODE.md](../ANEXO-CLAUDE-CODE.md) | Opcional | Nova conversa | `CLAUDE.md` (`@AGENTS.md`), `.claude/settings.json` e pontes leves para rules/skills/MCP |

---

## Regra de Ouro em Projetos Novos
**Não pule o `SPEC.md` nem o `Scaffold Neutro`, e nunca misture planejamento com execução na mesma conversa.** Quando a Fase 1 começa sobre um terreno neutro já testado e com `AGENTS.md` + `PLAN.md` validados, a aderência do agente dispara desde o primeiro arquivo.
