# Anexo [Opcional] — Integração com OpenCode (`opencode.json`)

## 1. Objetivo e Camada
- **Camada:** Anexo Opcional Pós-Harness (aplicável tanto a **Projetos Existentes** quanto a **Projetos Novos**, de qualquer stack).
- **Objetivo:** Fazer com que um agente **OpenCode** (ex.: rodando no Android Studio, VS Code ou terminal com qualquer modelo/API, como DeepSeek, OpenAI, Anthropic ou modelos locais) reutilize ao máximo o Harness já construído para o Google Antigravity, gerando um **`opencode.json`** moldado à stack e aos arquivos reais do repositório — sem duplicar instruções e sem interferir no Antigravity.

## 2. Pré-requisitos e Sessão Recomendada
- Núcleo Essencial do Harness já concluído e validado no projeto (`AGENTS.md`, `.gitignore`, `.aiexclude`, `.agents/rules/*.md`, `SPEC.md`, `PLAN.md`, `.agents/state/tasks.json`, `.agents/skills/` e `.agents/knowledge/INDEX.md`).
- **Sessão:** Nova conversa na raiz do projeto (pode ser executada no próprio Antigravity ou no OpenCode).
- **Convivência:** O Antigravity e o Android Studio ignoram `opencode.json`, então o arquivo convive com `.agents/` sem conflito.

## 3. O que o OpenCode já lê vs. o que este Anexo adapta

| Artefato do Harness | Comportamento nativo no OpenCode | Ação deste Anexo (`opencode.json`) |
| :--- | :--- | :--- |
| `AGENTS.md` | Lê automaticamente (padrão nativo) | Verifica existência (alerta se houver apenas `GEMINI.md`) e confirma ponteiros para `SPEC.md`, `PLAN.md`, `tasks.json` e `knowledge/`. |
| `.agents/skills/*/SKILL.md` | Descoberta automática (*Agent Skills*) | Garante `"permission.skill": { "*": "allow" }`. |
| `.agents/rules/*.md` | **Não** interpreta frontmatter `trigger:`/`globs:` | Lista em `"instructions"` as rules `always_on` e propõe seleção criteriosa das rules `glob` para não inflar tokens. |
| `.aiexclude` / `.geminiignore` | **Ignora** (respeita só `.gitignore`) | Traduz padrões sensíveis/segredos para `"deny"` em `permission.read` e `permission.edit` (regra *last-match-wins*). |
| Comandos de teste / `.agents/hooks.json` | **Não** executa `.agents/hooks.json` | Extrai os comandos reais de build/teste do `AGENTS.md` para `permission.bash` (`allow` para leitura/testes, `ask` como padrão, `deny` para ações destrutivas). |
| `.agents/mcp_config.json` / `.agents/plugins/` | **Não** lê o formato do Antigravity | Opcionalmente mapeia servidores MCP compatíveis para o bloco `"mcp"` do `opencode.json`, sempre usando variáveis de ambiente. |

## 4. Prompt Pronto para Copiar

````markdown
O Harness no modelo Google Antigravity deste projeto já está pronto. Quero gerar um arquivo `opencode.json` na raiz do repositório para que o agente **OpenCode** reutilize a estrutura existente com segurança, sem duplicar conteúdo e sem quebrar ou alterar o funcionamento no Antigravity.

FASE 1 — AUDITORIA E PROPOSTA (NÃO crie nem altere arquivos ainda):
1. Inspecione os artefatos do Harness já presentes no repositório:
   - `AGENTS.md` (e verifique se existe apenas `GEMINI.md` sem `AGENTS.md`).
   - `.aiexclude`, `.geminiignore` e `.gitignore`.
   - Todos os arquivos em `.agents/rules/*.md` (leia o frontmatter YAML `trigger`, `description` e `globs`).
   - `.agents/skills/*/SKILL.md` (apenas confirme se existem).
   - `.agents/mcp_config.json` ou `.agents/plugins/` (se existirem).
2. Apresente um resumo objetivo propondo o conteúdo do `opencode.json` com:
   - **Verificação do `AGENTS.md`:** informe se o `AGENTS.md` já existe e se ele aponta claramente para `SPEC.md`, `PLAN.md`, `.agents/state/tasks.json` e `.agents/knowledge/INDEX.md`. (Se só existir `GEMINI.md`, proponha criar/espelhar `AGENTS.md` antes.)
   - **`instructions` (economia de tokens):**
     - Inclua automaticamente todas as rules em `.agents/rules/*.md` com `trigger: always_on`.
     - Liste separadamente as rules com `trigger: glob`, `model_decision` ou `manual` e pergunte quais eu quero incluir (alertando que o OpenCode carrega tudo que estiver em `instructions` em toda sessão, sem filtrar por `globs`).
   - **`permission.read` e `permission.edit` (tradução do `.aiexclude`):**
     - Separe o que no `.aiexclude`/`.geminiignore` representa **segredos, chaves, credenciais, variáveis de ambiente ou arquivos locais sensíveis** (ex.: `.env`, `*.env.*`, `local.properties`, `*.jks`, `*.keystore`, `google-services.json`, `*.pem`, `*.key`, `secrets/*`, etc.) e proponha como `"deny"` após `"*": "allow"` (regra *last-match-wins*).
     - Ignore pastas puramente de build/cache que já estejam no `.gitignore` para manter o JSON limpo, mas aponte se houver pastas pesadas/geradas fora do `.gitignore` que mereçam `"deny"` em `read`.
   - **`permission.bash` (substituto parcial das travas de hooks):**
     - Defina `"*": "ask"` como padrão.
     - Extraia do `AGENTS.md` os comandos reais e seguros de verificação/teste/lint desta stack (além de `git status*`, `git diff*`, `git log*`) como `"allow"`.
     - Bloqueie (`"deny"`) comandos destrutivos ou de publicação remota (`git push*`, `rm *`, `del *`, `Remove-Item *`, resets destrutivos, etc.).
   - **`permission.skill`:** `"*": "allow"` para habilitar `.agents/skills/*/SKILL.md`.
   - **`mcp` (somente se houver MCP configurado em `.agents/`):** proponha o mapeamento equivalente sem nunca gravar credenciais em texto puro.

Aguarde minha aprovação ou ajustes antes de criar o arquivo.

FASE 2 — GERAÇÃO (somente após minha aprovação):
- Crie `opencode.json` na raiz do repositório usando `"$schema": "https://opencode.ai/config.json"`.
- NÃO altere `.agents/rules/`, `.agents/skills/`, `.agents/hooks.json` nem `.aiexclude` (salvo se eu aprovar explicitamente algum ajuste no `AGENTS.md`).
- NÃO escreva nenhuma API key (ex.: `DEEPSEEK_API_KEY`, `OPENAI_API_KEY`, tokens) dentro do `opencode.json` versionado no Git.
- Valide se o JSON gerado é sintaticamente válido e confirme que todas as regras `"deny"` vêm **depois** de `"*": "allow"` / `"*": "ask"`.
````

## 5. Checklist de Validação Humana
- [ ] `AGENTS.md` existe na raiz (não apenas `GEMINI.md`) e aponta para `SPEC.md`, `PLAN.md`, `.agents/state/tasks.json` e `.agents/knowledge/INDEX.md`?
- [ ] O bloco `"instructions"` inclui apenas as rules necessárias (sem carregar dezenas de arquivos `glob` desnecessários que inflam o custo de tokens na API)?
- [ ] Todos os arquivos sensíveis do `.aiexclude` (`.env`, keystores, `local.properties`, credenciais) estão com `"deny"` em `permission.read` e `permission.edit`, posicionados **após** `"*": "allow"`?
- [ ] O bloco `permission.bash` libera apenas leitura e testes reais da stack, mantendo `"*": "ask"` e bloqueando comandos destrutivos / `git push`?
- [ ] Nenhuma chave de API ou segredo foi escrita no `opencode.json`?
- [ ] O JSON está válido e o OpenCode consegue abrir a sessão no projeto reconhecendo `AGENTS.md` e as skills de `.agents/skills/`?
