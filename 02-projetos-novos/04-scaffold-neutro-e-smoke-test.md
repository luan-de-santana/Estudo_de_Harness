# Prompt 04 — Scaffold Neutro e 1º Smoke Test (Projetos Novos)

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (obrigatório — pré-requisito da Fase 1 do `PLAN.md`).
- **Objetivo:** Preparar o "terreno neutro" completo do projeto na stack escolhida (estrutura mínima de pastas, manifestos de configuração, dependências instaladas, ponto de entrada mínimo rodando e **1 smoke test verde**), **sem** implementar lógica de negócio, modelos de domínio nem features antes da Fase 1.

## 2. Pré-requisitos e Sessão Recomendada
- `SPEC.md`, `AGENTS.md`, `PLAN.md` e `.agents/state/tasks.json` prontos e validados.
- **Sessão:** **Nova conversa** (contexto limpo).
- **Nota:** Não é necessário criar `README.md` em cada pasta vazia (evite arquivos redundantes; use apenas os diretórios reais previstos para a stack).

## 3. Artefatos Antigravity Envolvidos
- Arquivos reais da stack escolhida no `SPEC.md` e `AGENTS.md` (manifesto de dependências, configs de compilador/linter/formatter, `.env.example`, entrypoint mínimo e 1º smoke test).
- Atualização da task da Fase 0 (`0.1`) em `PLAN.md` e `.agents/state/tasks.json`.

## 4. Prompt Pronto para Copiar

````markdown
Leia `SPEC.md`, `AGENTS.md`, `PLAN.md` e `.agents/state/tasks.json`.

Execute EXCLUSIVAMENTE o **Scaffold Neutro (Fase 0)** para a stack definida no `SPEC.md` e `AGENTS.md`, seguindo rigorosamente estas regras:

1. **Estrutura de Pastas e Configurações**
   - Crie apenas os diretórios essenciais previstos na arquitetura do `AGENTS.md` (não crie `README.md` vazio dentro de cada subpasta).
   - Crie os arquivos de configuração base da stack (manifesto de dependências, config de tipagem/compilador, linter/formatter, `.env.example`) e **instale de fato as dependências** no ambiente local.
   - NÃO modifique nem sobrescreva `SPEC.md`, `AGENTS.md`, `.aiexclude`, `.geminiignore`, `.agents/rules/` nem `PLAN.md` (apenas atualize o status da Fase 0 ao final).

2. **Ponto de Entrada Mínimo**
   - Conforme o tipo de aplicação definida no `SPEC.md`:
     - Se for API/Backend: servidor mínimo subindo apenas uma rota `/health` retornando status 200.
     - Se for Frontend/Web: layout/página base mínima renderizando sem erros.
     - Se for Mobile/Desktop/CLI/Lib: entrypoint mínimo inicializando sem erro (ex.: tela vazia ou comando `--help`/ping).

3. **Setup de Testes + 1º Smoke Test Real**
   - Configure o framework de testes definido no `AGENTS.md`.
   - Escreva e execute **1 smoke test real** provando que a aplicação/entrypoint/build sobe e responde corretamente.

4. **O QUE É PROIBIDO FAZER AGORA**
   - NÃO crie modelos de domínio, schemas de banco, regras de negócio, endpoints funcionais além de `/health` nem telas de feature.

5. **Critério de Conclusão**
   - Execute os comandos de build, lint e smoke test definidos no `AGENTS.md` e confirme exit code 0 com o output real.
   - Se passar, marque a task da Fase 0 no `PLAN.md` e atualize `.agents/state/tasks.json` com `"status": "done"`, `"passes": true` e a evidência real do comando executado.
````

## 5. Checklist de Validação Humana
- [ ] Todas as dependências estão realmente instaladas (não apenas declaradas no manifesto)?
- [ ] O projeto compila/sobe e o smoke test passou com evidência real de terminal?
- [ ] Nenhuma regra de negócio ou modelo de domínio foi implementado "por adiantamento"?
- [ ] Os arquivos `SPEC.md`, `AGENTS.md`, `PLAN.md` e `.agents/rules/` continuam intactos e coerentes com a estrutura criada?
- [ ] **Ação antes do Passo `05`:** Abra uma **nova conversa limpa** para criar as Skills do ciclo e a memória local (Passo `05`).
