# Prompt 02 — `AGENTS.md` Enxuto, Exclusões e `.agents/rules/` (Projetos Novos)

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (obrigatório).
- **Objetivo:** Definir, antes da primeira linha de código de aplicação, a constituição enxuta do projeto (`AGENTS.md`), os arquivos de exclusão de contexto da stack escolhida (`.gitignore`, `.aiexclude`, `.geminiignore`) e as regras modulares em `.agents/rules/*.md` no padrão oficial do Antigravity.

## 2. Pré-requisitos e Sessão Recomendada
- `SPEC.md` revisado e aprovado no Passo `01`.
- **Sessão:** Pode continuar logo após aprovar o `SPEC.md` ou abrir uma nova conversa.

## 3. Artefatos Antigravity Envolvidos
- `AGENTS.md` na raiz do projeto (sem frontmatter YAML; manter enxuto e bem abaixo de `24 KB`; orçamento global `20.000` tokens).
  - *Nota:* Se preferir separar regras específicas para Gemini, o Antigravity também descobre `GEMINI.md` com as mesmas regras.
- `.gitignore`, `.aiexclude` e `.geminiignore` ajustados à linguagem/stack definida no `SPEC.md`.
- `.agents/rules/*.md` com frontmatter YAML obrigatório em `snake_case` (`trigger: always_on | model_decision | glob | manual`, `globs:` e `description:` conforme o caso).
  - *Nota CLI:* `trigger: manual` (`@`-menção) funciona apenas no App/IDE, não na CLI `agy`. Para fluxos de CLI, prefira `always_on`, `glob`, `model_decision` ou uma Skill (`.agents/skills/<nome>/SKILL.md`) acionável via `/nome`.

## 4. Prompt Pronto para Copiar

````markdown
Leia o `SPEC.md` aprovado na raiz do projeto.

NÃO crie código de aplicação ainda. Crie apenas a camada de contexto, exclusão e regras no padrão oficial do Google Antigravity, adequada exatamente à stack escolhida no `SPEC.md`:

### 1. Arquivos de Exclusão (`.gitignore`, `.aiexclude`, `.geminiignore`)
Crie os três arquivos na raiz alinhados à stack definida no `SPEC.md`, cobrindo:
- Pastas de dependências e ambientes virtuais/cache da linguagem escolhida.
- Artefatos de compilação/build, logs, bancos locais temporários e cobertura de testes.
- Segredos (`.env`, `.env.*`, chaves `*.pem`/`*.key`, keystores, `credentials*.json`), mantendo `!.env.example` legível.

### 2. `AGENTS.md` Enxuto na Raiz
Regras anti-bloat (mantenha conciso, direto e focado apenas no que não será óbvio lendo arquivos depois):
- NÃO coloque frontmatter YAML no `AGENTS.md`.
- NÃO inclua textos genéricos ("escreva código limpo") nem descrições longas de pastas que o código já explicará.
- Inclua apenas:
  1. **Identidade e Stack** (exatamente conforme `SPEC.md`: linguagem, versões, framework, testes).
  2. **Comandos Canônicos** (instalar, rodar dev, build, suíte de testes, lint/format, migrations — coerentes com a stack escolhida).
  3. **Convenções e Fronteiras de Arquitetura** (nomenclatura, formato padrão de resposta/erro, onde ficam módulos e testes, e os nomes exatos dos módulos do `SPEC.md`).
  4. **Regras Obrigatórias e Anti-Patterns (O que NUNCA fazer)** (segurança, sem segredos hardcoded, regras de acoplamento/camadas da stack).
  5. **Protocolo TDD e Estado**: testes escritos antes da implementação (Red → Green → Refactor), gates verificáveis no terminal e atualização obrigatória de `PLAN.md` + `.agents/state/tasks.json`.

### 3. Rules Modulares em `.agents/rules/`
Crie rules curtas (máximo 30 linhas cada) usando exclusivamente frontmatter YAML em `snake_case` válido para Antigravity:
- `.agents/rules/seguranca-e-tdd.md` com `trigger: always_on` (invariantes curtas de segurança e ciclo TDD).
- 2 a 4 rules escopadas por camada definida no `SPEC.md` (ex.: API/domínio, persistência/dados, UI/telas, testes) usando `trigger: glob` com `globs: "<padrão da stack>"` ou `trigger: model_decision` com `description: "..."` clara.

Ao terminar, apresente os caminhos criados e confirme todos os comandos que ficaram registrados no `AGENTS.md`.
````

## 5. Checklist de Validação Humana
- [ ] Os comandos de build, teste e lint registrados no `AGENTS.md` fazem sentido para a stack que você escolheu?
- [ ] O `AGENTS.md` está enxuto e sem regras genéricas redundantes?
- [ ] As rules em `.agents/rules/*.md` usam `trigger:` em `snake_case` (`always_on`, `glob`, `model_decision`, `manual`) e `globs:` compatíveis com as extensões de arquivo da stack escolhida (sem depender de `manual` se usar a CLI `agy`)?
- [ ] **Ação antes do Passo `03`:** Feche esta conversa e abra uma **nova conversa limpa** para gerar o `PLAN.md` e `.agents/state/tasks.json`.
