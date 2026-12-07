# Trilha 01 — Projetos Existentes em Produção (Sem Contexto Pré-existente)

Esta pasta contém os prompts na **ordem exata** para implantar um Harness seguro no modelo **Google Antigravity** em um projeto que já está em produção e ainda não possui `SPEC.md`, `AGENTS.md` ou `GEMINI.md`.

Consulte também o [Guia Geral](../GUIA-HARNESS-ANTIGRAVITY.md) para entender o mapeamento completo dos artefatos.

---

## Ordem de Execução

```text
NÚCLEO ESSENCIAL (execute sempre nesta ordem)
  01. Exclusão de Contexto (.gitignore, .aiexclude, .geminiignore)
   ↓
  02. Discovery & SPEC.md (somente leitura — mapa real do sistema)
   ↓  [abrir nova conversa]
  03. AGENTS.md Enxuto & Rules (.agents/rules/*.md)
   ↓
  04. Mapa de Dependências (.agents/knowledge/dependency-map.md) + Testes de Caracterização
   ↓  [abrir nova conversa quando for trabalhar em uma demanda]
  05. Planejamento Cirúrgico (PLAN.md + .agents/state/tasks.json)
   ↓  [abrir nova conversa]
  06. Skills do Ciclo (/implementar, /review, /entrega, /registrar-aprendizado) + Memória Local

CAMADA AVANÇADA OPCIONAL (use conforme necessidade do projeto)
  07. Hooks Determinísticos no Windows (.agents/hooks.json)
  08. Servidores MCP & Plugins (.agents/plugins/ ou mcp_config.json)
  09. Auditoria e Redesign Visual de UI (UI-PROBLEMS.md)
  Anexo. Integração com OpenCode (opencode.json a partir do Harness pronto)
  Anexo. Integração com Claude Code (CLAUDE.md + .claude/ a partir do Harness pronto)
```

---

## Índice dos Prompts

| Ordem | Arquivo | Camada | Sessão Recomendada | O que entrega |
| :---: | :--- | :--- | :--- | :--- |
| `01` | [01-exclusao-de-contexto.md](01-exclusao-de-contexto.md) | Núcleo | Sessão inicial | `.gitignore`, `.aiexclude`, `.geminiignore` ajustados à stack real |
| `02` | [02-discovery-e-spec.md](02-discovery-e-spec.md) | Núcleo | **Nova conversa** (modo leitura) | `SPEC.md` com módulos, fluxos reais, pontos frágeis e candidatos a alto risco |
| `03` | [03-agents-md-e-rules.md](03-agents-md-e-rules.md) | Núcleo | Nova conversa | `AGENTS.md` enxuto + `.agents/rules/*.md` (`always_on` e `glob`) |
| `04` | [04-mapa-dependencias-e-testes.md](04-mapa-dependencias-e-testes.md) | Núcleo | Mesma ou nova | `.agents/knowledge/dependency-map.md` + testes de caracterização/smoke |
| `05` | [05-planejamento-cirurgico.md](05-planejamento-cirurgico.md) | Núcleo | **Nova conversa** por demanda | `PLAN.md` + `.agents/state/tasks.json` escopados para uma mudança específica |
| `06` | [06-skills-ciclo-e-memoria-local.md](06-skills-ciclo-e-memoria-local.md) | Núcleo | **Nova conversa** | `.agents/skills/` (`/implementar`, `/review`, `/entrega`, `/registrar-aprendizado`) + `.agents/knowledge/INDEX.md` |
| `07` | [07-opcional-hooks-windows.md](07-opcional-hooks-windows.md) | Avançado | Nova conversa | `.agents/hooks.json` + scripts Windows (`PreToolUse`, `PostToolUse`, `Stop`, `PreInvocation`) |
| `08` | [08-opcional-mcp-e-plugins.md](08-opcional-mcp-e-plugins.md) | Avançado | Nova conversa | `.agents/plugins/<nome>/` ou `mcp_config.json` |
| `09` | [09-opcional-auditoria-ui.md](09-opcional-auditoria-ui.md) | Avançado | Nova conversa | `UI-PROBLEMS.md` + direção estética aprovada |
| `Anexo` | [ANEXO-OPENCODE.md](../ANEXO-OPENCODE.md) | Opcional | Nova conversa | `opencode.json` gerado a partir do `.aiexclude`, `.agents/rules/` e `AGENTS.md` |
| `Anexo` | [ANEXO-CLAUDE-CODE.md](../ANEXO-CLAUDE-CODE.md) | Opcional | Nova conversa | `CLAUDE.md` (`@AGENTS.md`), `.claude/settings.json` e pontes leves para rules/skills/MCP |

---

## Regra de Ouro em Produção
**Nunca peça para o agente alterar código de negócio antes de concluir pelo menos os passos `01` a `04`.** Sem exclusão de ruído, mapa real e testes de caracterização, a IA faz suposições locais que causam regressões invisíveis em produção.

- **Atenção na CLI (`agy 1.5.7+`):** Novas sessões na CLI iniciam por padrão em **`Agent Mode: Auto`**. Durante o Discovery (`02`) e alterações de alto risco em produção, configure `Agent Mode: Default` ou `Tool Permission: strict` via `/config` (ou inicie com `--mode plan`).
