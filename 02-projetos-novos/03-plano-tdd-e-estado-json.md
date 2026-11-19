# Prompt 03 — Planejamento TDD (`PLAN.md` + `.agents/state/tasks.json`)

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (obrigatório — cria o contrato de execução antes do scaffold e de qualquer feature).
- **Objetivo:** Quebrar o `SPEC.md` em Sprints → Fases (Waves paralelas sem conflito de arquivos) → Tasks atômicas com **testes críticos definidos antes do código**, acompanhado do contrato estruturado `.agents/state/tasks.json`.

## 2. Pré-requisitos e Sessão Recomendada
- `SPEC.md` e `AGENTS.md` + `.agents/rules/` concluídos e validados.
- **Sessão:** **Abra uma conversa NOVA (contexto limpo)** em modo somente planejamento.
- **Importante:** Após aprovar o `PLAN.md`, feche esta conversa antes de rodar o Passo `04` (Scaffold).

## 3. Artefatos Antigravity Envolvidos
- `PLAN.md` na raiz do projeto.
- `.agents/state/tasks.json` (estado verificável por task, com `"passes": false` por padrão).

## 4. Prompt Pronto para Copiar

````markdown
Leia `SPEC.md` e `AGENTS.md` na raiz do projeto.

MODO SOMENTE PLANEJAMENTO:
- NÃO crie código-fonte, pastas do projeto nem instale dependências ainda.
- Crie apenas `PLAN.md` na raiz e `.agents/state/tasks.json`.

Gere o plano completo respeitando estas regras obrigatórias:
1. **Fase 0 explícita = Scaffold Neutro**: defina a preparação da estrutura base, dependências, entrypoint mínimo e 1º smoke test antes da Fase 1.
2. **Hierarquia do `PLAN.md`**:
   - `## Sprint [n] — [critério de entrega verificável em 1 frase]`
   - `### Fase [n] — [nome]`
     - `> Dependências: [fases anteriores ou "nenhuma"]`
     - `> Paralelismo: [quais tasks desta fase são genuinamente independentes (tocam arquivos diferentes) ou "sequencial"]`
     - `> Gate da Fase: [comando exato de terminal do AGENTS.md que retorna exit code 0]`
   - `#### Task [n.n] — [nome descritivo focado]`
     - `- Perfil / Subagente sugerido:` [ex.: domínio/backend, frontend/UI, dados, integração, QA]
     - `- Input:` [o que precisa estar pronto antes]
     - `- Output:` [arquivo(s), função/classe, endpoint ou tela com assinatura/contrato exato — NUNCA vago]
     - `- Testes críticos (escritos ANTES do código):`
       - `- [ ] Happy path:` [Dado / Quando / Então concreto com input e output esperados]
       - `- [ ] Error path:` [input inválido/falha -> erro explícito tratado]
       - `- [ ] Contrato:` [obrigatório sempre que a task consumir output de outra task ou integrar módulos]
3. **Independência real nas Waves**:
   - Duas tasks que editam o mesmo arquivo NÃO podem ficar em paralelo na mesma fase.
   - Nenhuma task de integração pode ficar na mesma fase das tasks base que ela conecta.
4. **Use exatamente os nomes de módulos definidos no `SPEC.md`**.
5. **Seções futuras**: inclua ao final uma seção vazia `## Próxima sessão`.

Crie também `.agents/state/tasks.json` espelhando todas as tasks do `PLAN.md`:
```json
{
  "project": "nome-do-projeto",
  "updatedAt": "YYYY-MM-DD",
  "tasks": [
    {
      "id": "0.1",
      "phase": 0,
      "title": "Scaffold neutro e smoke test",
      "dependsOn": [],
      "parallelGroup": "wave-0",
      "targetFiles": ["..."],
      "criticalTests": ["..."],
      "verificationCommand": "...",
      "status": "pending",
      "passes": false,
      "evidence": ""
    }
  ]
}
```

Ao terminar, liste:
- Quantas fases existem e qual é o gate de terminal de cada uma.
- Quais tasks de cada fase podem rodar em paralelo sem conflito de arquivos.
````

## 5. Checklist de Validação Humana
- [ ] A Fase 0 (`Scaffold Neutro`) está separada da Fase 1 (domínio/features)?
- [ ] Cada task especifica arquivos e assinaturas/contratos exatos (e você não vê nomes genéricos como *"criar Utils/Manager"* sem decomposição)?
- [ ] Todas as tasks têm pelo menos 2 testes críticos concretos (Happy path + Error path) e tasks de integração têm Teste de Contrato?
- [ ] Tasks marcadas como paralelas realmente não tocam os mesmos arquivos?
- [ ] **Ação antes do Passo `04`:** Feche esta conversa e abra uma **nova conversa limpa** para executar o Scaffold.
