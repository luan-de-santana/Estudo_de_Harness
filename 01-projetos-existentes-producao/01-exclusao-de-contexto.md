# Prompt 01 — Exclusão de Contexto e Proteção de Segredos (Produção)

## 1. Objetivo e Camada
- **Camada:** Núcleo Essencial (obrigatório — primeiro passo em qualquer projeto existente).
- **Objetivo:** Impedir que o Antigravity e o Android Studio indexem ou carreguem diretórios de build, dependências, logs, caches e arquivos sensíveis (`.env`, keystores, credenciais), economizando janela de contexto e reduzindo risco de vazamento antes do Discovery.

## 2. Pré-requisitos e Sessão Recomendada
- Abrir o projeto no **Antigravity** (ou terminal/IDE na raiz do repositório).
- **Sessão:** Conversa nova na raiz do projeto.
- **Importante:** Não peça ainda para o agente analisar toda a lógica do sistema — primeiro proteja o que ele não deve ler.

## 3. Artefatos Antigravity Envolvidos
- `.gitignore` (base de versionamento e proteção contra commits acidentais).
- `.aiexclude` (padrão oficial do Android Studio / Gemini Code Assist; mesma sintaxe do `.gitignore`).
- `.geminiignore` (exclusão de contexto para sessões CLI/agente).
- *Ressalva de segurança:* Arquivos de ignore evitam indexação e leitura automática, mas **solicitações explícitas** ainda podem ler caminhos se o arquivo existir no disco; nunca deixe segredos reais sem proteção adicional (variáveis de ambiente, cofre ou bloqueio via `PreToolUse` no passo `07`).

## 4. Prompt Pronto para Copiar

````markdown
Você está preparando um projeto EXISTENTE em produção para trabalhar com segurança usando o Google Antigravity.

REGRAS CRÍTICAS DESTA ETAPA:
- NÃO altere nenhum código-fonte, configuração de negócio, dependência ou comportamento do sistema.
- NÃO leia o conteúdo de arquivos de segredos (`.env*`, `*.pem`, `*.key`, `*.jks`, `*.keystore`, `credentials*`, `service-account*`). Apenas verifique os nomes dos arquivos/pastas na raiz e na árvore de diretórios.

PASSO A PASSO:
1. Inspecione apenas a estrutura de diretórios (listagem de pastas e arquivos de manifesto/configuração como `pom.xml`, `build.gradle*`, `package.json`, `pyproject.toml`, `requirements.txt`, etc.) para identificar:
   - Qual(is) linguagem(ns), build tools e frameworks este projeto usa.
   - Quais pastas são geradas por build, compilação, cache, dependências, testes ou IDE.
   - Se existem `.gitignore`, `.aiexclude` ou `.geminiignore` já criados.
2. Sem apagar regras úteis que já existam no `.gitignore`, crie ou atualize os três arquivos abaixo na raiz do projeto com sintaxe padrão `.gitignore`:
   - `.gitignore`: garantindo exclusão de segredos, artefatos compilados, caches, logs e bancos locais.
   - `.aiexclude`: cobrindo dependências, diretórios de build/cache da stack detectada, arquivos binários/mídia pesados, logs e todos os arquivos sensíveis/credenciais (se houver `.env.example` ou template público seguro, mantenha-o legível com `!.env.example`).
   - `.geminiignore`: alinhado ao `.aiexclude` para proteger a janela de contexto em sessões CLI/agente.
3. Ao finalizar, apresente:
   - A stack detectada no projeto.
   - O resumo do que foi adicionado/mantido em cada arquivo de exclusão.
   - Um alerta caso você tenha visto pelo nome algum arquivo potencialmente sensível já rastreado no Git ou exposto na pasta.
````

## 5. Checklist de Validação Humana
- [ ] O agente listou corretamente a linguagem/stack real do projeto sem inventar nada?
- [ ] Nenhum arquivo de código de produção foi alterado (`git status` ou diff mostra apenas `.gitignore`, `.aiexclude`, `.geminiignore`)?
- [ ] Pastas pesadas da stack estão cobertas (ex.: `.gradle/`, `build/`, `target/`, `node_modules/`, `.venv/`, `__pycache__/`, `dist/`)?
- [ ] Arquivos sensíveis (`.env*`, `local.properties` se contiver chaves, `*.keystore`, `*.jks`, `*.pem`, `credentials*.json`) estão bloqueados nos três arquivos?
- [ ] Após salvar, reinicie ou abra uma **nova conversa** para que a exclusão tenha efeito completo antes do Passo `02`.
