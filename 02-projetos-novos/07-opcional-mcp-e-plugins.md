# Prompt 07 [Opcional] — Servidores MCP e Plugins do Projeto (Projetos Novos)

## 1. Objetivo e Camada
- **Camada:** Avançado Opcional (use quando a aplicação precisar integrar o agente diretamente a banco de dados local/docker, browser, APIs de teste, emulador ou ferramentas externas via protocolo tipado).
- **Objetivo:** Avaliar quais servidores MCP realmente aceleram o desenvolvimento do projeto novo e configurá-los no modelo oficial do Antigravity (`.agents/plugins/<nome>/` para pacote versionado, `.agents/mcp_config.json` para MCP direto no workspace ou `~/.gemini/config/mcp_config.json` para uso global).

## 2. Pré-requisitos e Sessão Recomendada
- `SPEC.md`, `AGENTS.md` e `PLAN.md` validados.
- **Sessão:** Nova conversa na raiz do projeto.
- **Transportes suportados pelo Antigravity:** `stdio` (local) e `Streamable HTTP` (remoto). Transporte legado HTTP+SSE não é suportado nativamente.

## 3. Artefatos Antigravity Envolvidos
- Plugin de workspace versionado: `.agents/plugins/<nome>/plugin.json` + `.agents/plugins/<nome>/mcp_config.json` (valide com `agy plugin validate --strict <caminho>`, que também detecta UTF-8 BOM no Windows e transportes SSE legados).
- Configuração direta no workspace (sem empacotar plugin): `.agents/mcp_config.json`.
- Ou configuração global do usuário: `~/.gemini/config/mcp_config.json`.

## 4. Prompt Pronto para Copiar

````markdown
Leia `SPEC.md`, `AGENTS.md` e `PLAN.md`.

Quero avaliar se conectar ou criar um servidor MCP (Model Context Protocol) agregará valor real ao desenvolvimento e aos testes deste projeto novo.

FASE 1 — PROPOSTA (NÃO crie arquivos ainda):
1. Analise a stack e as integrações definidas no `SPEC.md` (banco de dados, APIs, filas, frontend/browser, mobile/emulador, documentação).
2. Proponha até 3 opções práticas de MCP para este projeto, detalhando para cada uma:
   - Se há servidor MCP oficial/maduro disponível ou se seria um servidor customizado mínimo.
   - Quais tools tipadas ele disponibilizaria e qual ganho concreto traz durante implementação ou testes.
   - Onde faz mais sentido configurar: **Plugin de workspace** (`.agents/plugins/<nome>/plugin.json` + `mcp_config.json`), **Workspace direto** (`.agents/mcp_config.json`) ou **Global** (`~/.gemini/config/mcp_config.json`).

Aguarde eu escolher qual opção implementar.

FASE 2 — CONFIGURAÇÃO (somente após minha escolha):
- Configure usando transporte `stdio` ou `Streamable HTTP` (NÃO use SSE legado).
- Nunca escreva senhas, tokens ou chaves reais em arquivos versionados — use variáveis de ambiente.
- Se criarmos um servidor MCP customizado no projeto, inclua validações estritas de entrada, descrições claras em todos os parâmetros, tratamento de erro explícito sem derrubar o servidor e um `README.md` com os passos exatos de instalação.
- Se criar um plugin em `.agents/plugins/<nome>/`, valide com `agy plugin validate --strict <caminho-do-plugin>` antes de finalizar (captura problemas comuns no Windows como UTF-8 BOM em JSON e transportes legados).
- Ao final, explique como verificar as tools (**Additional Options (...) > MCP Servers** na IDE/App ou `/mcp` e `/plugin` na CLI `agy`) e execute uma chamada de validação.
````

## 5. Checklist de Validação Humana
- [ ] O MCP configurado realmente elimina trabalho manual repetitivo ou melhora a verificação (ex.: consultar schema local, validar endpoints/UI)?
- [ ] Nenhuma credencial sensível foi gravada em texto puro em arquivos versionados?
- [ ] Se houver plugin em `.agents/plugins/`, o comando `agy plugin validate --strict` passou sem erros?
- [ ] O servidor aparece conectado em **Additional Options (...) > MCP Servers** (ou `/mcp` na CLI) e respondeu a uma chamada de teste?
