# Prompt 08 [Opcional] — Servidores MCP e Plugins do Projeto

## 1. Objetivo e Camada
- **Camada:** Avançado Opcional (use quando o agente precisar consultar banco de dados, logs, APIs internas, documentação viva ou browser/ferramentas externas de forma tipada em vez de improvisar comandos soltos no terminal).
- **Objetivo:** Identificar os 3 gargalos externos de maior retorno para o projeto em produção e configurar o servidor MCP escolhido no padrão oficial do Antigravity (Plugin de workspace em `.agents/plugins/` ou configuração global em `~/.gemini/config/mcp_config.json`).

## 2. Pré-requisitos e Sessão Recomendada
- `SPEC.md` e `AGENTS.md` validados.
- **Sessão:** Nova conversa na raiz do projeto.
- **Regras de transporte do Antigravity:** Suporta **Stdio** (local) e **Streamable HTTP** (remoto). Transporte legado HTTP+SSE **não** é suportado nativamente (use ponte stdio como `mcp-remote` se algum servidor antigo só falar SSE).

## 3. Artefatos Antigravity Envolvidos
- **Plugin versionado por projeto (recomendado para equipe/pacote completo):**
  - `.agents/plugins/<nome-do-plugin>/plugin.json`
  - `.agents/plugins/<nome-do-plugin>/mcp_config.json`
  - *(Nota: em plugins nativos do Antigravity, `mcp_config.json` e `hooks.json` ficam diretamente na raiz do diretório do plugin; valide sempre com `agy plugin validate --strict <caminho>`, que também detecta UTF-8 BOM no Windows e transportes SSE legados).*
- **Configuração direta no workspace (sem empacotar plugin):** `.agents/mcp_config.json`.
- **Opção global na sua máquina:** `~/.gemini/config/mcp_config.json`.
- **MCP customizado (se necessário):** Código do servidor na linguagem mais adequada ao ambiente (definida com você na conversa), com tratamento explícito de erros e descrições claras nos parâmetros.

## 4. Prompt Pronto para Copiar

````markdown
Leia `SPEC.md` e `AGENTS.md`.

Quero avaliar se vale a pena conectar ou criar um servidor MCP (Model Context Protocol) para aumentar a segurança e autonomia neste projeto em produção.

FASE 1 — DIAGNÓSTICO E PROPOSTA (NÃO crie arquivos ainda):
1. Analise quais ferramentas externas, bancos de dados, filas, serviços locais ou consultas repetitivas aparecem no `SPEC.md`.
2. Verifique quais integrações poderiam ser expostas como tools tipadas de **somente leitura primeiro** (ex.: consultar schema/dados mascarados, ler logs sanitizados, consultar status de serviço/emulador, inspecionar endpoints/UI).
3. Proponha 3 opções concretas de MCP para este projeto, informando para cada uma:
   - Se já existe MCP oficial/confiável pronto ou se seria um servidor customizado leve.
   - Lista exata de tools que ele exporia e que erro/improviso manual eliminaria.
   - Riscos de segurança em produção (ex.: exigir modo read-only) e onde deveria ser configurado:
     - **Plugin de workspace** (`.agents/plugins/<nome>/plugin.json` + `mcp_config.json`) para pacotes completos versionados,
     - **Workspace direto** (`.agents/mcp_config.json`) quando quiser conectar só o MCP no projeto, OU
     - **Global** (`~/.gemini/config/mcp_config.json`).

Aguarde eu escolher qual opção implementar (ou se prefiro não usar MCP agora).

FASE 2 — IMPLEMENTAÇÃO (só após minha escolha):
- Configure usando transporte `stdio` ou `Streamable HTTP` (NÃO use transporte legado SSE).
- Nunca coloque credenciais ou tokens em texto puro dentro de `mcp_config.json` versionado no Git — use variáveis de ambiente.
- Se criarmos um servidor MCP customizado no repositório, inclua um `README.md` de setup, validação estrita de parâmetros, modo read-only para consultas de produção e tratamento de erro sem derrubar o servidor.
- Se criar um plugin em `.agents/plugins/<nome>/`, valide-o com `agy plugin validate --strict <caminho-do-plugin>` antes de encerrar (captura problemas comuns no Windows como UTF-8 BOM em JSON e transportes legados).
- Ao concluir, mostre como inspecionar as tools descobertas (**Additional Options (...) > MCP Servers** na IDE/App ou `/mcp` e `/plugin` na CLI `agy`) e valide uma chamada real somente leitura.
````

## 5. Checklist de Validação Humana
- [ ] O MCP escolhido opera em modo seguro/read-only contra dados de produção (ou aponta apenas para banco/ambiente local)?
- [ ] Nenhuma senha, API key ou token real foi hardcoded dentro de `mcp_config.json` versionado?
- [ ] Se houver plugin em `.agents/plugins/`, o comando `agy plugin validate --strict` passou sem erros?
- [ ] O servidor aparece conectado em **Additional Options (...) > MCP Servers** (ou `/mcp` na CLI) e respondeu a uma consulta de teste?
