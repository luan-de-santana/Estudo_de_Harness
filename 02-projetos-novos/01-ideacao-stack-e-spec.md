# Prompt 01 — Ideação, Escolha de Stack na Conversa e `SPEC.md` (Projetos Novos)

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (obrigatório — primeiro passo de qualquer projeto novo).
- **Objetivo:** Conduzir uma entrevista estruturada com você no chat para esclarecer requisitos, decidir juntos a **linguagem, framework e arquitetura mais viáveis**, eliminar ambiguidades e consolidar tudo em um `SPEC.md` verificável e testável — antes de existir qualquer linha de código.

## 2. Pré-requisitos e Sessão Recomendada
- Pasta vazia (ou recém-inicializada com `git init`) aberta no **Antigravity** (ou Android Studio se já souber que será um projeto Android/Kotlin criado pelo wizard).
- **Sessão:** Conversa nova em modo de planejamento/diálogo.
- **Dica:** Você pode combinar este prompt com o comando `/brainstorming` do Antigravity se quiser explorar alternativas arquiteturais passo a passo antes de fechar o `SPEC.md`.

## 3. Artefatos Antigravity Envolvidos
- `SPEC.md` na raiz do projeto (único arquivo gerado ao final da entrevista e após sua aprovação explícita).

## 4. Prompt Pronto para Copiar

````markdown
Quero iniciar um projeto NOVO do zero com engenharia de contexto estruturada (Harness).

REGRAS CRÍTICAS DESTA ETAPA:
- NÃO crie código-fonte, scaffold, arquivos de projeto nem instale dependências ainda.
- NÃO assuma uma linguagem de programação ou framework por conta própria: quero decidir a stack com você nesta conversa (posso usar Java, Kotlin/Android, Python, JavaScript/TypeScript ou outra opção se fizer mais sentido técnico).

IDEIA INICIAL DO PROJETO:
[DESCREVA AQUI EM POUCAS FRASES O PROBLEMA, QUEM VAI USAR E O QUE O SISTEMA PRECISA FAZER]

PREFERÊNCIAS OU RESTRIÇÕES INICIAIS (opcional):
[EX.: "mobile Android offline-first", "API leve + painel web", "sem preferência de linguagem — sugira a melhor", etc.]

CONDUZA EM DUAS ETAPAS:

### Etapa 1 — Entrevista e Definição de Stack (responda só com perguntas e opções primeiro)
Faça perguntas objetivas (sem despejar tudo de uma vez se houver muita coisa em aberto) para fechar comigo:
1. Problema central, usuários e fluxos principais (e o que está FORA do escopo da v1).
2. Restrições não funcionais (plataforma, escala, offline/online, autenticação, integrações externas, prazo/simplicidade).
3. **Proposta de Stack e Arquitetura:** apresente 2 ou 3 combinações reais de linguagem/framework/banco adequadas ao problema com prós, contras e sua recomendação explícita, para eu escolher.

### Etapa 2 — Geração do `SPEC.md` (somente após eu responder e aprovar a stack)
Depois que eu confirmar as respostas e a stack, gere `SPEC.md` na raiz do projeto contendo:
1. **Problema, Usuários e Escopo da v1** (incluindo seção explícita **Fora de Escopo / Non-Goals**).
2. **Stack e Decisões Técnicas Aprovadas** (linguagem, versões alvo, frameworks, persistência e por quê foram escolhidos).
3. **Módulos Lógicos do Sistema** (nomes consistentes que serão reutilizados no `AGENTS.md` e `PLAN.md`).
4. **Requisitos Funcionais em Seções Pequenas e Verificáveis** — cada funcionalidade deve ter:
   - Pelo menos **1 exemplo concreto** de entrada e saída esperada (payload, comando, tela ou retorno).
   - **Casos de borda e tratamento de erro explícito** (timeouts, validação, falhas externas — zero requisitos implícitos).
   - **Critério de aceitação testável** (que possa virar teste automatizado).
5. **Contratos e Integrações Externas** (limites, autenticação, variáveis de ambiente necessárias).

Pare na Etapa 1 agora e comece a conversa comigo.
````

## 5. Checklist de Validação Humana
- [ ] Você escolheu explicitamente a linguagem, framework, banco e arquitetura na conversa antes de o `SPEC.md` ser escrito?
- [ ] O `SPEC.md` deixa claro o que está **FORA** do escopo da v1?
- [ ] Toda funcionalidade tem pelo menos 1 exemplo concreto de input/output e casos de erro explícitos (nenhuma frase vaga como *"deve ser rápido"* ou *"funcionar bem"*)?
- [ ] Não há seções marcadas com `"TBD"` ou `"a definir depois"` em partes essenciais da v1?
