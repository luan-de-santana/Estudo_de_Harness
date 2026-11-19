# Prompt 05 — Planejamento Cirúrgico (`PLAN.md` + `.agents/state/tasks.json`)

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (execute sempre que for iniciar uma nova demanda, correção de bug ou evolução controlada em produção).
- **Objetivo:** Separar planejamento de execução gerando um contrato duplo: `PLAN.md` (plano legível em Sprints/Fases/Waves com testes críticos definidos antes do código) e `.agents/state/tasks.json` (estado estruturado com `"passes": false` por padrão, evitando falsos "prontos" entre sessões).

## 2. Pré-requisitos e Sessão Recomendada
- Passos `01` a `04` concluídos.
- **Sessão:** **Abra uma conversa NOVA (contexto limpo)** exclusivamente para planejar esta demanda.
- **Modo:** Somente planejamento (não implementar código de aplicação nesta conversa). Após aprovar o plano, feche esta conversa e abra outra para implementar.

## 3. Artefatos Antigravity Envolvidos
- `PLAN.md` na raiz do projeto (ou atualizado por demanda/sprint).
- `.agents/state/tasks.json` (contrato de estado em JSON conforme padrão Anthropic 2026).

## 4. Prompt Pronto para Copiar

````markdown
Leia `SPEC.md`, `AGENTS.md`, `.agents/knowledge/dependency-map.md` e (se existir) `.agents/knowledge/INDEX.md`.

MODO SOMENTE PLANEJAMENTO:
- NÃO altere nenhum arquivo de código-fonte nem de teste ainda.
- Gere/atualize apenas `PLAN.md` na raiz e `.agents/state/tasks.json`.

DEMANDA ATUAL A PLANEJAR:
[DESCREVA AQUI O BUG, FEATURE OU REFATORAÇÃO DESEJADA EM PRODUÇÃO]

Antes de fechar o plano, se houver qualquer ambiguidade na demanda que mude escopo, contrato público ou risco em módulo `ALTO` do `dependency-map.md`, faça perguntas objetivas primeiro e aguarde minha resposta.

Com tudo claro, gere:

### 1. `PLAN.md` seguindo exatamente esta hierarquia:
- `## Sprint / Demanda — [critério de entrega verificável em 1 frase]`
- `### Fase [n] — [nome]`
  - `> Dependências: [fases anteriores ou "nenhuma"]`
  - `> Paralelismo: [quais tasks desta fase são genuinamente independentes (não tocam os mesmos arquivos) ou "sequencial"]`
  - `> Gate da Fase: [comando exato de terminal que deve retornar exit code 0 antes de avançar]`
- `#### Task [n.n] — [nome descritivo focado]`
  - `- Escopo / Arquivos alvo:` [caminhos exatos; em produção manter escopo mínimo]
  - `- Risco (dependency-map):` [ALTO / MÉDIO / BAIXO + consumidores afetados]
  - `- Input:` [o que precisa estar pronto]
  - `- Output:` [entregável específico: arquivo, função, endpoint ou componente com assinatura/contrato exato]
  - `- Testes críticos (definidos ANTES do código):`
    - `- [ ] Happy path:` [Dado / Quando / Então concreto]
    - `- [ ] Error path:` [input inválido/falha externa -> comportamento esperado]
    - `- [ ] Contrato/Regressão:` [obrigatório se tocar módulo com dependentes ou integração entre tasks]

### 2. `.agents/state/tasks.json`
Crie ou atualize `.agents/state/tasks.json` espelhando todas as tasks do `PLAN.md` nesta estrutura:
```json
{
  "demand": "nome-curto-da-demanda",
  "updatedAt": "YYYY-MM-DD",
  "tasks": [
    {
      "id": "1.1",
      "phase": 1,
      "title": "Nome curto da task",
      "risk": "BAIXO|MEDIO|ALTO",
      "dependsOn": [],
      "parallelGroup": "wave-1",
      "targetFiles": ["caminho/exato"],
      "criticalTests": ["Happy path...", "Error path..."],
      "verificationCommand": "comando exato do AGENTS.md",
      "status": "pending",
      "passes": false,
      "evidence": ""
    }
  ]
}
```

REGRAS OBRIGATÓRIAS DO PLANO:
1. Nenhuma task pode ter output vago ("ajustar módulo", "corrigir bug").
2. Tasks na mesma fase/wave NÃO podem editar o mesmo arquivo.
3. Nenhuma task de integração na mesma fase das tasks base que ela integra.
4. Toda task tem pelo menos 2 testes críticos concretos (Happy path + Error path) e toda alteração em módulo `MÉDIO` ou `ALTO` exige teste de regressão/contrato.
5. Inclua ao final uma seção `## Próxima sessão` (para ser preenchida pelo `/entrega` ao encerrar cada sessão).
6. Ao terminar, liste: quantas fases existem, quais tasks podem rodar em paralelo e quais módulos de risco `ALTO` serão tocados.
````

## 5. Checklist de Validação Humana
- [ ] O escopo no `PLAN.md` está cirúrgico (sem aproveitar a demanda para refatorar módulos não relacionados)?
- [ ] Cada task aponta arquivos exatos, assinaturas claras e testes concretos (não genéricos)?
- [ ] Tasks marcadas como paralelas realmente tocam arquivos diferentes e não dependem do output uma da outra?
- [ ] `.agents/state/tasks.json` foi criado com `"passes": false` em todas as tasks novas?
- [ ] **Ação antes de implementar:** Feche esta conversa de planejamento e abra uma **nova conversa limpa** para o Passo `06` (ou para rodar `/implementar`).
