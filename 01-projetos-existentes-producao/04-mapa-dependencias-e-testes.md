# Prompt 04 — Mapa de Dependências Críticas e Testes de Caracterização (Produção)

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (obrigatório).
- **Objetivo:** Mapear exatamente quem depende de quem nos módulos críticos do sistema (`.agents/knowledge/dependency-map.md`) e garantir uma rede mínima de segurança com **testes de caracterização / smoke tests** antes de alterar qualquer regra de negócio em produção.

## 2. Pré-requisitos e Sessão Recomendada
- `SPEC.md` (Passo `02`) e `AGENTS.md` + `.agents/rules/` (Passo `03`) validados.
- **Sessão:** Pode continuar na mesma sessão do Passo `03` ou abrir uma nova conversa.
- **Atenção:** Se o projeto ainda não tiver nenhuma suíte de testes automatizados, este prompt instrui o agente a propor os testes de caracterização e pedir sua aprovação antes de criar arquivos de teste.

## 3. Artefatos Antigravity Envolvidos
- `.agents/knowledge/dependency-map.md` (mapa de acoplamento e risco `ALTO / MÉDIO / BAIXO`).
- Testes de caracterização / smoke na pasta e framework nativos da stack do projeto (ou plano de testes manuais estruturado se houver limitação de ambiente).

## 4. Prompt Pronto para Copiar

````markdown
Leia o `SPEC.md`, o `AGENTS.md` e as rules em `.agents/rules/`.

Esta etapa tem duas partes em sequência. NÃO modifique nenhum código de negócio existente.

### Parte 1 — Mapa de Dependências em `.agents/knowledge/dependency-map.md`
Analise os módulos/arquivos críticos listados no `SPEC.md` (os mais referenciados e os fluxos centrais de produção) e gere `.agents/knowledge/dependency-map.md` contendo para cada módulo/arquivo crítico:
1. **Responsabilidade real** em 1–2 linhas.
2. **Depende de (`depends on`)**: módulos, bancos, serviços externos ou configs que ele consome.
3. **Usado por (`used by`)**: todos os arquivos/módulos chamadores encontrados no repositório.
4. **Contratos públicos**: endpoints, funções/métodos públicos, schemas, eventos ou telas expostas.
5. **Classificação de risco e protocolo**:
   - **ALTO** (usado por > 15–20 arquivos ou núcleo financeiro/autenticação/dados críticos): nunca editar sem mapear 100% dos chamadores e ter teste de caracterização/regressão antes.
   - **MÉDIO** (usado por 5–15 arquivos): listar chamadores afetados e validar contrato antes de editar.
   - **BAIXO** (usado por < 5 arquivos / standalone): alteração mais segura, ainda exige smoke test após edição.

### Parte 2 — Testes de Caracterização / Smoke Tests (Rede de Segurança)
Verifique o estado real dos testes do projeto:
1. Rode os testes já existentes usando o comando confirmado no `AGENTS.md` (se houver) e reporte o resultado real (quantos passam/falham).
2. Identifique os fluxos críticos sem cobertura automatizada.
3. **Antes de criar ou editar qualquer arquivo de teste**, apresente uma proposta objetiva com:
   - Quais 3 a 5 testes de caracterização (que apenas congelam/validam o comportamento ATUAL de produção sem alterá-lo) ou smoke tests devem ser criados primeiro usando o framework nativo da stack.
   - Caso algum fluxo dependa de infraestrutura externa difícil de isolar, qual mock/container/fake mínimo ou roteiro manual verificável deve ser usado.
4. Aguarde minha confirmação antes de escrever os testes de caracterização (e ao criá-los, confirme que todos passam contra o código atual sem alterar o código de produção).
````

## 5. Checklist de Validação Humana
- [ ] O arquivo `.agents/knowledge/dependency-map.md` reflete os chamadores reais do projeto (sem arquivos inventados)?
- [ ] A classificação `ALTO / MÉDIO / BAIXO` faz sentido para a criticidade real do seu negócio em produção?
- [ ] Se você aprovou a criação dos testes de caracterização, todos passaram contra o código atual **sem modificar** o comportamento de produção?
- [ ] Os globs de `.agents/rules/modulos-criticos.md` estão alinhados com os itens `ALTO` do `dependency-map.md`?
