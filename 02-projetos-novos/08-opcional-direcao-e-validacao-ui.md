# Prompt 08 [Opcional] — Direção Estética e Validação Visual de UI (Projetos Novos)

## 1. Objetivo e Camada
- **Camada:** Avançado Opcional (use em projetos novos que possuem interface web, mobile ou desktop para evitar estética genérica de IA e garantir validação visual real após implementação).
- **Objetivo:** Definir uma direção visual comprometida e específica (tipografia, paleta/tokens, densidade, estados de erro/vazio/carregamento e diferenciação) antes de gerar telas, e fechar o loop com inspeção visual real (`/browser` no Antigravity ou screenshots/emulador no mobile).

## 2. Pré-requisitos e Sessão Recomendada
- `SPEC.md`, `AGENTS.md` e `PLAN.md` criados.
- **Sessão:** Nova conversa dedicada ao design visual antes de implementar as tasks de UI do `PLAN.md`.

## 3. Artefatos Antigravity Envolvidos
- `docs/ui-direction.md` (ou atualização da seção de UI no `SPEC.md` + criação opcional de uma rule `.agents/rules/ui-design-system.md` com `trigger: glob` apontando para os arquivos de tela/componentes).

## 4. Prompt Pronto para Copiar

````markdown
Leia `SPEC.md` e `AGENTS.md`.

Antes de qualquer código de tela ou componente visual ser escrito, quero definir uma direção estética intencional e específica para este projeto novo, evitando padrões genéricos de IA (sem "moderno e limpo", sem layouts idênticos sem hierarquia).

ETAPA 1 — DIREÇÃO ESTÉTICA (NÃO gere código de UI ainda):
Com base no público, plataforma (web, Android/Kotlin, desktop) e propósito definidos no `SPEC.md`, apresente para minha aprovação:
1. **Propósito e Tom Visual Específico** (ex.: utilitário técnico denso, editorial, tátil de alto contraste — nunca apenas "moderno e limpo").
2. **Tipografia e Hierarquia** (famílias tipográficas, escala de títulos/corpo/labels/números e por quê combinam com o produto).
3. **Sistema de Cores e Tokens Semânticos** (fundo, superfície, bordas, texto primário/secundário, cor de ação primária, estados de sucesso/aviso/erro, contraste acessível).
4. **Arquitetura de Layout, Espaçamento e Estados Obrigatórios** (o que todo componente/tela deve tratar: loading, vazio, erro e dados longos/responsividade).
5. **Regras de Ouro Visuais** (o que evitar para manter consistência).

Aguarde minha aprovação ou ajustes na Etapa 1.

ETAPA 2 — REGISTRO NO HARNESS (após minha aprovação):
- Salve a direção aprovada em `docs/ui-direction.md`.
- Crie uma rule compacta (máx. 30 linhas) em `.agents/rules/ui-design-system.md` com frontmatter YAML `trigger: glob` e `globs:` apontando para os diretórios/extensões de UI da stack do projeto, fixando os tokens e restrições aprovados.
- Adicione ao critério de validação visual das tasks de UI no `PLAN.md`:
  - Para **Web**: validar renderização, responsividade e ausência de erros visuais usando `/browser` do Antigravity contra `docs/ui-direction.md`.
  - Para **Mobile/Desktop**: validar via preview/emulador ou screenshots comparados contra `docs/ui-direction.md`.
````

## 5. Checklist de Validação Humana
- [ ] A direção visual foge de descrições vagas e define tipografia, tokens semânticos, hierarquia e estados (loading/empty/error)?
- [ ] `.agents/rules/ui-design-system.md` usa `trigger: glob` com `globs:` corretos para os arquivos de UI da sua stack?
- [ ] Os critérios de validação visual foram incorporados às tasks de UI no `PLAN.md`?
