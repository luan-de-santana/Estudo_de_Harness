# Prompt 02 — Discovery do Sistema e Geração do `SPEC.md` (Produção)

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (obrigatório).
- **Objetivo:** Fazer engenharia reversa estruturada do sistema em produção — em modo **estritamente somente leitura** de código — para gerar o `SPEC.md` real (o que o sistema faz hoje, módulos lógicos, fluxos críticos e núcleos de alto acoplamento).

## 2. Pré-requisitos e Sessão Recomendada
- Passo `01` concluído (`.aiexclude` e `.geminiignore` ativos).
- **Sessão:** Abra uma **conversa nova** após salvar os arquivos de exclusão do Passo `01`.
- Se o repositório for muito grande, peça ao agente para trabalhar por módulos ou usar subagente de pesquisa somente leitura (`research`), mantendo esta sessão focada apenas em mapear o sistema.

## 3. Artefatos Antigravity Envolvidos
- `SPEC.md` na raiz do projeto (ou `docs/SPEC.md` se o projeto já tiver convenção própria de docs — o padrão do Harness é `SPEC.md` na raiz).

## 4. Prompt Pronto para Copiar

````markdown
Leia a estrutura do repositório respeitando `.aiexclude` e `.geminiignore`.

MODO SOMENTE LEITURA DE CÓDIGO:
- NÃO edite, mova, renomeie nem delete nenhum arquivo de código ou configuração existente.
- Seu único arquivo de saída permitido nesta etapa é `SPEC.md` na raiz do projeto.
- Não adivinhe nada: se algo não estiver explícito no código, marque claramente como `[A CONFIRMAR COM O DONO DO SISTEMA]`.

Analise o codebase real (incluindo arquivos de build, rotas/entrypoints, camadas de domínio, persistência, integrações externas e testes existentes) e gere `SPEC.md` contendo exatamente estas seções:

1. **Visão Geral e Propósito de Negócio**
   - O que o sistema parece fazer na prática, quem são os usuários/consumidores e quais são os principais fluxos ponta a ponta.
2. **Stack e Ambiente Detectados**
   - Linguagem(ns), versões encontradas nos manifestos, frameworks, banco(s) de dados, mensageria/serviços externos e ferramenta de build/testes.
3. **Mapa de Módulos Lógicos**
   - Agrupamento dos arquivos/pacotes por responsabilidade real de negócio e seus respectivos entrypoints.
4. **Núcleos Críticos (Top 10–20 Arquivos/Módulos Mais Referenciados)**
   - Os arquivos, classes ou módulos mais importados/chamados por outras partes do sistema (maior risco de efeito colateral).
5. **Módulos Aparentemente Isolados (Standalone)**
   - Partes com baixo acoplamento (candidatas mais seguras para evoluções iniciais).
6. **Integrações Externas, Restrições Implícitas e Dívidas Visíveis**
   - APIs externas, jobs/crons, configurações sensíveis esperadas por variável de ambiente, ausência de testes em fluxos críticos e pontos frágeis observados.
7. **Perguntas em Aberto para Validação Humana**
   - Lista objetiva de regras de negócio ou decisões que o código sozinho não explica.

Ao concluir, não implemente nada. Apresente um resumo dos módulos encontrados e as perguntas da seção 7 para eu validar o `SPEC.md`.
````

## 5. Checklist de Validação Humana
- [ ] O agente criou apenas `SPEC.md` e não tocou em nenhum código de produção?
- [ ] A stack, versões e entrypoints listados correspondem exatamente ao que roda em produção?
- [ ] Os fluxos de negócio principais e integrações externas críticas estão corretos?
- [ ] Você respondeu e ajustou manualmente no `SPEC.md` os pontos marcados como `[A CONFIRMAR COM O DONO DO SISTEMA]`?
- [ ] **Ação antes do Passo `03`:** Corrija qualquer erro conceitual no `SPEC.md` agora e abra uma **nova conversa** para o Passo `03`.
