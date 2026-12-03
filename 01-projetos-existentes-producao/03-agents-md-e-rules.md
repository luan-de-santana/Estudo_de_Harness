# Prompt 03 — `AGENTS.md` Enxuto e Rules Modulares em Produção

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (obrigatório).
- **Objetivo:** Criar a "constituição operacional" do projeto em produção (`AGENTS.md` enxuto + `.agents/rules/*.md`), registrando apenas o que **não é inferível** lendo o código (comandos exatos, restrições de segurança, convenções locais e zonas de alto risco) sem causar bloat de contexto.

## 2. Pré-requisitos e Sessão Recomendada
- `SPEC.md` validado e corrigido no Passo `02`.
- **Sessão:** **Nova conversa** (contexto limpo).

## 3. Artefatos Antigravity Envolvidos
- `AGENTS.md` na raiz do projeto:
  - Sem frontmatter YAML (sempre ativo para o workspace).
  - Limite técnico do Antigravity: máximo `24 KB` (`24.000` bytes) por arquivo e orçamento global de `20.000` tokens somando regras `always_on` + globais.
  - **Regra anti-bloat (ETH Zurich 2026):** Não incluir árvore de pastas óbvia nem descrições genéricas de código limpo; manter compacto e acionável.
  - *(Nota: Se desejar instruções exclusivas para Gemini CLI/Antigravity separadas de outros agentes, o Antigravity também lê `GEMINI.md` com a mesma regra).*
- `.agents/rules/*.md`:
  - Frontmatter YAML obrigatório com `trigger:` em **`snake_case`** (`always_on`, `model_decision`, `glob`, `manual`).
  - Se `trigger: glob`, usar `globs: "..."` (padrões separados por vírgula). Se `trigger: model_decision`, incluir `description: "..."` clara.
  - *Nota CLI:* `trigger: manual` (`@`-menção) só funciona no App/IDE, não na CLI `agy`. Se usar a CLI, prefira `always_on`, `glob`, `model_decision` ou crie uma Skill (`.agents/skills/<nome>/SKILL.md`) acionável por `/nome`.
  - **Nunca** usar `paths:` (sintaxe do Claude Code) nem `alwaysOn`/`modelDecision` em camelCase, pois o Antigravity descarta silenciosamente arquivos com frontmatter inválido.

## 4. Prompt Pronto para Copiar

````markdown
Leia o `SPEC.md` validado na raiz do projeto e inspecione os arquivos de configuração/build apenas o suficiente para confirmar comandos exatos de execução, build, lint e testes.

NÃO altere código de aplicação. Crie apenas os artefatos de contexto e regras no padrão oficial do Google Antigravity:

### 1. Criar `AGENTS.md` na raiz do projeto
Regras obrigatórias de formato e economia de contexto:
- NÃO coloque frontmatter YAML no `AGENTS.md`.
- NÃO inclua árvore completa de diretórios, resumos genéricos do sistema nem conselhos óbvios como "escreva código limpo".
- Mantenha o arquivo enxuto (idealmente abaixo de 120–150 linhas e muito abaixo do limite de 24 KB), contendo SOMENTE informação não inferível e restrições reais de produção:
  1. **Identidade e Stack Confirmada** (2–4 linhas, sem texto longo).
  2. **Comandos Verificados** (build, run local, testes, lint/format, migrations se houver — usando apenas comandos reais encontrados no projeto; se algum não existir, marque `[NÃO CONFIGURADO]`).
  3. **Restrições Críticas de Produção (O que NUNCA fazer)**:
     - Nunca mover ou renomear arquivos/módulos existentes sem aprovação explícita.
     - Nunca alterar mais de um módulo lógico por sessão sem plano aprovado.
     - Nunca alterar contratos públicos (APIs, schemas, eventos, assinaturas públicas, rotas) sem mapear todos os consumidores antes.
     - Nunca rodar migrations destrutivas ou comandos em ambiente de produção sem confirmação explícita.
     - Nunca commitar ou imprimir segredos/tokens.
  4. **Convenções e Decisões Não Óbvias do Projeto** (apenas padrões reais adotados que parecem contraintuitivos ou exigem consistência estrita, com o "porquê").
  5. **Protocolo de Trabalho** (referência curta ao `PLAN.md`, `.agents/state/tasks.json` e `.agents/knowledge/INDEX.md`).

### 2. Criar Rules Modulares em `.agents/rules/`
Crie arquivos pequenos (máximo 30 linhas cada), objetivos e com frontmatter YAML estritamente no padrão Antigravity (`snake_case`):
- `.agents/rules/producao-seguranca.md` usando `trigger: always_on` (regras curtas de segurança, segredos e escopo mínimo em produção).
- `.agents/rules/modulos-criticos.md` usando `trigger: glob` e `globs:` apontando para os caminhos dos módulos críticos identificados no `SPEC.md` (instruindo a consultar `.agents/knowledge/dependency-map.md` e listar consumidores antes de editar).
- Se aplicável à arquitetura descoberta (ex.: camada de API/endpoints, persistência/migrations, UI/telas ou suíte de testes), crie 1 a 3 rules adicionais escopadas com `trigger: glob` (`globs: "..."`) ou `trigger: model_decision` (`description: "..."`) contendo apenas regras específicas daquele domínio sem repetir o `AGENTS.md`.

Ao terminar, liste os arquivos criados, mostre os globs/triggers configurados e aponte qualquer comando que esteja `[NÃO CONFIGURADO]` para eu confirmar.
````

## 5. Checklist de Validação Humana
- [ ] O `AGENTS.md` está enxuto, sem frontmatter YAML e sem árvore de diretórios/texto genérico inchado?
- [ ] Todos os comandos de build, teste e lint listados no `AGENTS.md` realmente existem e funcionam na sua máquina?
- [ ] Todos os arquivos em `.agents/rules/*.md` possuem `trigger:` válido (`always_on`, `model_decision`, `glob`, `manual`) em `snake_case` (e nenhum usa `paths:` nem depende de `manual` se você opera via CLI `agy`)?
- [ ] Os `globs:` em `modulos-criticos.md` cobrem de fato as pastas/arquivos mais sensíveis do seu projeto em produção?
