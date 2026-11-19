# Prompt 09 [Opcional] — Auditoria Visual e Redesign de UI (Produção)

## 1. Objetivo e Camada
- **Camada:** Avançado Opcional (use apenas em projetos que possuem interface gráfica — web, desktop ou mobile — e precisam de diagnóstico visual antes de mexer no layout).
- **Objetivo:** Evitar "AI slop" (interfaces genéricas sem hierarquia visual) gerando primeiro um diagnóstico concreto (`UI-PROBLEMS.md`) com evidência visual real (via `/browser` no Antigravity para web, ou capturas/inspector de tela para mobile Kotlin/Android), definindo depois uma direção estética específica antes de alterar componentes.

## 2. Pré-requisitos e Sessão Recomendada
- Núcleo Essencial (`01` a `06`) configurado.
- Aplicação rodando localmente (servidor web local ou emulador/dispositivo mobile com screenshots anexados no chat).
- **Sessão:** Nova conversa dedicada ao diagnóstico visual.

## 3. Artefatos Antigravity Envolvidos
- `UI-PROBLEMS.md` na raiz (ou `docs/UI-PROBLEMS.md`).
- Especificação visual aprovada antes de gerar `PLAN.md` e editar código de UI (pode usar `/brainstorming` ou `/browser` nativos do Antigravity).

## 4. Prompt Pronto para Copiar

````markdown
Leia `SPEC.md` e `AGENTS.md`.

Quero auditar e melhorar a interface deste projeto em produção SEM quebrar fluxos funcionais e SEM cair em layout genérico de IA.

ETAPA 1 — DIAGNÓSTICO VISUAL (NÃO altere código de produção ainda):
1. Identifique pela stack do projeto como esta interface é executada/visualizada:
   - Se for **Web**: utilize a capacidade de browser do Antigravity (`/browser` ou ferramenta de navegação disponível) na URL local que eu informar, navegue pelas telas principais e capture evidências visuais.
   - Se for **Mobile (ex.: Android/Kotlin) ou Desktop**: analise os arquivos de tela/componentes atuais e peça ou inspecione os screenshots/estados reais que eu enviar nesta conversa.
2. Gere `UI-PROBLEMS.md` com uma seção por tela/fluxo analisado, sendo cirúrgico e específico (ex.: *"Tela X usa peso visual idêntico entre ação primária e secundária, contraste baixo no texto auxiliar e tabela sem estado vazio"* — NUNCA escreva *"design parece antigo/genérico"*):
   - Problemas de hierarquia visual e escaneabilidade.
   - Inconsistências de espaçamento, tipografia, paleta, estados de erro/carregamento/vazio e acessibilidade (contraste, toque/foco).
   - Padrões genéricos presentes e elementos de negócio que NÃO podem desaparecer por restrição de produção.

ETAPA 2 — DIREÇÃO ESTÉTICA (aguarde aprovação antes de codar):
Com base no `UI-PROBLEMS.md`, proponha uma direção estética concreta adaptada ao público do sistema (NÃO use termos vagos como "moderno e limpo"):
- Tipografia escolhida e justificativa.
- Sistema de cores/tokens (fundo, superfície, texto, destaque, erro/sucesso).
- Comportamento de layout, densidade de informação e estados interativos.
- O que muda vs. o que permanece intacto em cada componente principal.

Pare ao final da Etapa 2 e aguarde minha aprovação antes de gerar plano no `PLAN.md` ou editar qualquer tela.
````

## 5. Checklist de Validação Humana
- [ ] O `UI-PROBLEMS.md` aponta problemas concretos e verificáveis nas telas reais, sem alucinar componentes que não existem?
- [ ] A direção estética proposta é específica (tipografia, tokens/cores, densidade, estados) e respeita a identidade do seu produto?
- [ ] Nenhum arquivo de UI foi editado antes da sua aprovação?
- [ ] Após aprovar a direção, você abriu o fluxo de planejamento (`05-planejamento-cirurgico.md`) para criar as tasks de redesign com validação visual final?
