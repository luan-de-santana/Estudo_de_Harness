# Guia de Harness para Google Antigravity

Coleção prática de prompts, fluxos e convenções para estruturar **Engenharia de Contexto (Harness)** usando os artefatos nativos do **Google Antigravity** (`AGENTS.md`, `GEMINI.md`, `.agents/rules/`, `.agents/skills/`, `.agents/state/tasks.json`, `.agents/knowledge/` e `.agents/hooks.json`), com foco em **Windows** e portabilidade para fluxos em **Android Studio / Kotlin** e outras stacks.

## Por onde começar

Leia primeiro o guia de arquitetura e mapeamento de artefatos:

- **[GUIA-HARNESS-ANTIGRAVITY.md](GUIA-HARNESS-ANTIGRAVITY.md)** — princípios, modelo oficial de artefatos do Antigravity e regras de operação.

Depois, escolha a trilha correspondente ao estado do seu projeto e execute os prompts **na ordem exata**:

1. **Projeto já existente em produção** (sem `SPEC.md`, `AGENTS.md` ou `GEMINI.md`):
   - Comece por **[01-projetos-existentes-producao/00-visao-geral-e-ordem.md](01-projetos-existentes-producao/00-visao-geral-e-ordem.md)**
2. **Projeto novo do zero**:
   - Comece por **[02-projetos-novos/00-visao-geral-e-ordem.md](02-projetos-novos/00-visao-geral-e-ordem.md)**

## Como usar este guia

- **Uma sessão por papel:** respeite as quebras de conversa indicadas em cada trilha (não misture descoberta/planejamento com implementação ou code review).
- **Núcleo primeiro, camada opcional depois:** execute o núcleo essencial (`01` a `06` em projetos existentes; `01` a `05` em projetos novos) antes de adicionar hooks no Windows, servidores MCP ou auditoria visual de UI.
- **Valide os checklists:** cada prompt termina com um checklist de validação humana antes de avançar para o próximo passo.

## Já usa versões anteriores deste guia?

Se você já configurou o Harness em um projeto (existente ou novo) e quer apenas aplicar as atualizações recentes sem refazer do zero:

- **[GUIA-ATUALIZACAO-HARNESS.md](GUIA-ATUALIZACAO-HARNESS.md)** — checklist por artefato e prompt de migração cirúrgica.

## Também usa OpenCode ou Claude Code no projeto?

Depois de concluir o núcleo do Harness (em projeto novo ou existente), use os anexos opcionais para reutilizar o mesmo Harness em outros agentes (ex.: como alternativa ou *fallback* quando a cota semanal do Google acabar) sem duplicar instruções:

- **[ANEXO-OPENCODE.md](ANEXO-OPENCODE.md)** — integração opcional com OpenCode (`opencode.json`, para Android Studio, VS Code ou terminal com DeepSeek ou qualquer API).
- **[ANEXO-CLAUDE-CODE.md](ANEXO-CLAUDE-CODE.md)** — integração opcional com Claude Code (`CLAUDE.md`, `.claude/settings.json` e pontes leves para rules/skills/MCP).

## Estrutura do repositório

- `GUIA-HARNESS-ANTIGRAVITY.md` — visão geral, tradução de conceitos e regras de ouro.
- `GUIA-ATUALIZACAO-HARNESS.md` — guia de atualização para projetos já configurados.
- `ANEXO-OPENCODE.md` — anexo opcional para gerar `opencode.json` reutilizando o Harness já pronto.
- `ANEXO-CLAUDE-CODE.md` — anexo opcional para criar a camada fina de adaptação do Claude Code reutilizando o Harness já pronto.
- `01-projetos-existentes-producao/` — trilha para sistemas legados ou já em produção.
- `02-projetos-novos/` — trilha para criação de projetos do zero.

## Licença

Distribuído sob a licença **MIT**. Consulte [LICENSE](LICENSE) para mais detalhes.
