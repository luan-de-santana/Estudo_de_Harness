# Anexo [Opcional] — Integração com Claude Code (`CLAUDE.md` + `.claude/`)

## 1. Objetivo e Camada
- **Camada:** Anexo Opcional Pós-Harness (aplicável tanto a **Projetos Existentes** quanto a **Projetos Novos**, de qualquer stack).
- **Objetivo:** Permitir usar o **Claude Code** (CLI ou extensão de IDE) como alternativa ou *fallback* (ex.: quando a cota semanal do Google Antigravity acabar) **reutilizando integralmente o Harness já construído**, por meio de uma camada fina de adaptação (`CLAUDE.md`, `.claude/settings.json`, pontes leves para rules/skills e `.mcp.json` opcional) — **sem duplicar conteúdo** e **sem interferir no Antigravity ou no Android Studio**.

## 2. Pré-requisitos e Sessão Recomendada
- Núcleo Essencial do Harness já concluído e validado no projeto (`AGENTS.md`, `.gitignore`, `.aiexclude`, `.agents/rules/*.md`, `SPEC.md`, `PLAN.md`, `.agents/state/tasks.json`, `.agents/skills/` e `.agents/knowledge/INDEX.md`).
- **Sessão:** Nova conversa na raiz do projeto (pode ser executada no próprio Antigravity ou no Claude Code).
- **Convivência:** O Google Antigravity e o Android Studio ignoram `CLAUDE.md`, `.claude/` e `.mcp.json`; mantendo `AGENTS.md` e `.agents/` como **fonte única de verdade**, qualquer evolução futura no Harness passa a valer automaticamente para os dois ambientes.

## 3. O que o Claude Code já lê vs. o que este Anexo adapta

| Artefato do Harness | Comportamento nativo no Claude Code | Camada de adaptação deste Anexo |
| :--- | :--- | :--- |
| `AGENTS.md` | Lê `CLAUDE.md` como entrada principal (nem sempre lê `AGENTS.md` sozinho) | Cria um `CLAUDE.md` enxuto na raiz com `@AGENTS.md` (sintaxe oficial de importação, zero duplicação). |
| `.agents/rules/*.md` | **Não** interpreta `.agents/rules/` nem frontmatter `trigger:`/`globs:` | Importa rules `always_on` no `CLAUDE.md` via `@.agents/rules/<arquivo>.md`; para rules `glob`, cria pontes finas em `.claude/rules/<arquivo>.md` usando frontmatter `paths:` + referência ao arquivo canônico em `.agents/rules/`. |
| `.agents/skills/*/SKILL.md` | Descobre skills nativamente em `.claude/skills/*/SKILL.md` | Cria pontes leves (*thin wrappers*) em `.claude/skills/<nome>/SKILL.md` apontando para `.agents/skills/<nome>/SKILL.md` (compatível com Git no Windows sem exigir privilégio de symlink), ou opcionalmente um *junction* local (`mklink /J`). |
| `.aiexclude` / `.geminiignore` | **Ignora** (respeita `.gitignore`, mas não `.aiexclude`) | Traduz padrões sensíveis/segredos para `permissions.deny` (`Read(...)`, `Edit(...)`, `Write(...)`) em `.claude/settings.json`. *(Ordem de precedência no Claude Code: `deny` → `ask` → `allow`.)* |
| Comandos de teste / `.agents/hooks.json` | **Não** executa `.agents/hooks.json` (formato/payload incompatível) | Extrai os comandos reais de build/teste/lint do `AGENTS.md` para `permissions.allow` (`Bash(...)`), bloqueia comandos destrutivos/remotos em `permissions.deny` e mantém operações sensíveis em `permissions.ask`. |
| `.agents/mcp_config.json` / `.agents/plugins/` | **Não** lê o formato do Antigravity | Opcionalmente mapeia servidores MCP compatíveis para `.mcp.json` na raiz do projeto, sempre usando variáveis de ambiente (nunca segredos em texto puro). |
| `SPEC.md`, `PLAN.md`, `.agents/state/tasks.json`, `.agents/knowledge/` | Lê normalmente como arquivos do repositório | Mantidos intactos e referenciados pelo `AGENTS.md` (importado pelo `CLAUDE.md`). |

## 4. Prompt Pronto para Copiar

````markdown
O Harness no modelo Google Antigravity deste projeto já está pronto. Quero criar uma **camada fina de adaptação para o Claude Code** (`CLAUDE.md`, `.claude/settings.json` e pontes leves para rules/skills/MCP quando aplicável) para que eu possa usar o Claude Code como alternativa ou fallback sem refazer o Harness, sem duplicar regras e sem quebrar ou alterar o funcionamento no Antigravity.

FASE 1 — AUDITORIA E PROPOSTA (NÃO crie nem altere arquivos ainda):
1. Inspecione os artefatos do Harness já presentes no repositório:
   - `AGENTS.md` (e verifique se existe apenas `GEMINI.md` sem `AGENTS.md`).
   - `.aiexclude`, `.geminiignore` e `.gitignore`.
   - Todos os arquivos em `.agents/rules/*.md` (leia o frontmatter YAML `trigger`, `description` e `globs`).
   - Todas as pastas em `.agents/skills/*/SKILL.md` (leia `name` e `description`).
   - `.agents/mcp_config.json` ou `.agents/plugins/` (se existirem).
2. Apresente um resumo objetivo propondo a camada de adaptação mínima com:
   - **`CLAUDE.md` na raiz (ponte enxuta — zero duplicação):**
     - Confirme se `AGENTS.md` existe e aponta para `SPEC.md`, `PLAN.md`, `.agents/state/tasks.json` e `.agents/knowledge/INDEX.md`. (Se só existir `GEMINI.md`, proponha criar/espelhar `AGENTS.md` antes.)
     - Proponha um `CLAUDE.md` mínimo importando `@AGENTS.md` e as rules `always_on` via `@.agents/rules/<arquivo>.md` (respeitando o limite recomendado de contexto enxuto).
   - **`.claude/rules/*.md` (somente para rules com `trigger: glob`):**
     - Liste as rules `glob` encontradas em `.agents/rules/` e proponha criar pontes finas em `.claude/rules/<arquivo>.md` convertendo `globs:` para `paths:` no frontmatter YAML e importando/referenciando o arquivo canônico em `.agents/rules/<arquivo>.md` sem copiar o texto inteiro.
     - Liste separadamente rules `model_decision` ou `manual` e pergunte se quero importá-las ou deixá-las apenas sob demanda.
   - **`.claude/skills/` (descoberta de skills no Windows/Git):**
     - Liste as skills encontradas em `.agents/skills/*/SKILL.md` e pergunte qual estratégia prefiro:
       - **Opção A (Recomendada para Windows + Git):** criar arquivos-ponte leves em `.claude/skills/<nome>/SKILL.md` contendo apenas o frontmatter (`name` e `description`) e uma instrução direta para ler e executar integralmente `.agents/skills/<nome>/SKILL.md`.
       - **Opção B (Local via Windows Junction):** orientar o comando `mklink /J .claude\skills .agents\skills` e adicionar `.claude/skills/` ao `.gitignore`.
   - **`.claude/settings.json` (tradução do `.aiexclude` + travas de comandos):**
     - Lembre-se de que a precedência no Claude Code é **`deny` → `ask` → `allow`** (primeira regra que casa vence).
     - **`permissions.deny`:** traduza os padrões sensíveis/segredos do `.aiexclude`/`.geminiignore` (ex.: `.env`, `.env.*`, `local.properties`, `*.jks`, `*.keystore`, `google-services.json`, `*.pem`, `*.key`, `secrets/**`, etc.) para regras `Read(...)`, `Edit(...)` e `Write(...)`; e bloqueie comandos destrutivos ou de publicação remota em `Bash(...)` (ex.: `Bash(git push *)`, `Bash(git push --force *)`, `Bash(rm -rf *)`, `Bash(del *)`, `Bash(Remove-Item *)`).
     - **`permissions.ask`:** proponha comandos sensíveis que exijam confirmação explícita (ex.: migrações, alterações de dependências, deploy).
     - **`permissions.allow`:** extraia do `AGENTS.md` os comandos reais e seguros de build/teste/lint desta stack, além de leitura Git (`Bash(git status *)`, `Bash(git diff *)`, `Bash(git log *)`).
     - Ignore pastas puramente de build/cache já cobertas pelo `.gitignore` para manter o JSON limpo.
   - **`.mcp.json` (somente se houver MCP configurado em `.agents/`):** proponha o mapeamento equivalente usando apenas variáveis de ambiente, nunca credenciais em texto puro.

Aguarde minha aprovação ou ajustes antes de criar qualquer arquivo.

FASE 2 — GERAÇÃO (somente após minha aprovação):
- Crie apenas os arquivos aprovados (`CLAUDE.md`, `.claude/settings.json`, pontes aprovadas em `.claude/rules/` e `.claude/skills/`, e `.mcp.json` se aprovado).
- NÃO altere nem duplique o conteúdo de `.agents/rules/`, `.agents/skills/`, `.agents/hooks.json` nem `.aiexclude` (salvo se eu aprovar explicitamente algum ajuste no `AGENTS.md`).
- NÃO escreva nenhuma chave de API (ex.: `ANTHROPIC_API_KEY`, tokens, senhas) nos arquivos versionados no Git.
- Valide se `.claude/settings.json` (e `.mcp.json`, se criado) são JSONs sintaticamente válidos e confirme se todos os caminhos de `@`-import em `CLAUDE.md` existem exatamente no repositório.
````

## 5. Checklist de Validação Humana
- [ ] `CLAUDE.md` na raiz é enxuto, importa `@AGENTS.md` e não duplica instruções que já vivem em `AGENTS.md` ou `.agents/`?
- [ ] As rules `always_on` estão importadas sem duplicação e as rules `glob` usam `paths:` em `.claude/rules/` apontando para a fonte única em `.agents/rules/`?
- [ ] As skills de `.agents/skills/` ficaram acessíveis no Claude Code (via ponte leve versionada ou junction local no Windows) sem copiar o conteúdo integral dos `SKILL.md`?
- [ ] Todos os arquivos sensíveis do `.aiexclude` (`.env`, keystores, `local.properties`, credenciais) estão bloqueados em `permissions.deny` (`Read`, `Edit`, `Write`) no `.claude/settings.json`?
- [ ] `permissions.allow` libera apenas leitura e testes reais da stack, mantendo comandos destrutivos e `git push` em `permissions.deny`?
- [ ] Nenhuma chave de API ou segredo foi escrita em `.claude/settings.json` ou `.mcp.json`?
- [ ] O Claude Code abre a sessão na raiz do projeto reconhecendo `CLAUDE.md` (via `@AGENTS.md`), as permissões de `.claude/settings.json` e as skills via `/<nome>`?
