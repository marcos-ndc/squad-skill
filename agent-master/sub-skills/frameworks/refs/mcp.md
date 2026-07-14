# MCP — Model Context Protocol

> Versão de referência: `mcp==1.3.0` (Python), `@modelcontextprotocol/sdk==1.8.0` (TypeScript)
> Verificar versões mais recentes: https://pypi.org/project/mcp/ | https://www.npmjs.com/package/@modelcontextprotocol/sdk

## O que é MCP

MCP é o protocolo nativo do Claude para integrar ferramentas externas. É a forma mais eficiente de dar capacidades a agentes Claude — seja em Claude Code, Claude Desktop ou via API. Um servidor MCP expõe **tools**, **resources** e **prompts** que o Claude usa automaticamente.

```
Claude (host)
    ↕ protocolo MCP (stdio ou SSE)
MCP Server (seu código)
    ↕ chamadas reais
APIs / Banco de Dados / Sistema de Arquivos
```

## Quando usar MCP
- Integração **nativa com Claude Code** e Claude Desktop
- Dar ao agente acesso a **APIs externas, bancos de dados ou sistemas de arquivos**
- Criar **ferramentas reutilizáveis** entre múltiplos agentes/projetos
- Quando precisa de **integração de primeira classe** com o ecossistema Anthropic

## Conceitos

```
Tool      → função que o Claude pode chamar (ex: buscar dados, executar código)
Resource  → dado que o Claude pode ler (ex: arquivo, URL, documento)
Prompt    → template de prompt que o Claude pode usar
Transport → como Claude e o servidor se comunicam: stdio (local) ou SSE (remoto)
```

---

## Exemplo funcional — MCP Server em Python

```python
# pip install mcp==1.3.0 httpx==0.27.0
# Verificar versões mais recentes no PyPI

from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp import types
import httpx
import json

# Inicializar o servidor MCP
app = Server("meu-agente-server")

# Tool 1: Buscar dados de uma API
@app.list_tools()
async def list_tools() -> list[types.Tool]:
    return [
        types.Tool(
            name="buscar_clima",
            description="Busca o clima atual de uma cidade",
            inputSchema={
                "type": "object",
                "properties": {
                    "cidade": {
                        "type": "string",
                        "description": "Nome da cidade (ex: São Paulo)"
                    }
                },
                "required": ["cidade"]
            }
        ),
        types.Tool(
            name="calcular",
            description="Realiza cálculos matemáticos",
            inputSchema={
                "type": "object",
                "properties": {
                    "expressao": {
                        "type": "string",
                        "description": "Expressão matemática (ex: 2 + 2 * 3)"
                    }
                },
                "required": ["expressao"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict) -> list[types.TextContent]:
    if name == "buscar_clima":
        cidade = arguments["cidade"]
        # Exemplo com API pública (sem autenticação)
        async with httpx.AsyncClient() as client:
            resp = await client.get(
                f"https://wttr.in/{cidade}?format=j1",
                timeout=10.0
            )
            data = resp.json()
            temp = data["current_condition"][0]["temp_C"]
            desc = data["current_condition"][0]["weatherDesc"][0]["value"]
            return [types.TextContent(
                type="text",
                text=f"Clima em {cidade}: {temp}°C, {desc}"
            )]

    elif name == "calcular":
        expressao = arguments["expressao"]
        # ATENÇÃO: eval é perigoso em produção — use biblioteca segura
        # pip install simpleeval==0.9.13
        from simpleeval import simple_eval
        resultado = simple_eval(expressao)
        return [types.TextContent(
            type="text",
            text=f"Resultado: {resultado}"
        )]

    raise ValueError(f"Tool desconhecida: {name}")

# Resource: expor um documento para o Claude ler
@app.list_resources()
async def list_resources() -> list[types.Resource]:
    return [
        types.Resource(
            uri="config://sistema",
            name="Configuração do Sistema",
            description="Configurações e contexto do sistema atual",
            mimeType="application/json"
        )
    ]

@app.read_resource()
async def read_resource(uri: str) -> str:
    if uri == "config://sistema":
        return json.dumps({
            "versao": "1.0.0",
            "ambiente": "producao",
            "features": ["buscar_clima", "calcular"]
        })
    raise ValueError(f"Resource desconhecido: {uri}")

# Ponto de entrada — transporte stdio (para Claude Code/Desktop)
async def main():
    async with stdio_server() as (read_stream, write_stream):
        await app.run(read_stream, write_stream, app.create_initialization_options())

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

## Configurar no Claude Code / Claude Desktop

```json
// ~/.claude/claude_desktop_config.json (Claude Desktop)
// ou .claude/settings.json (Claude Code)
{
  "mcpServers": {
    "meu-agente": {
      "command": "python",
      "args": ["/caminho/para/meu_server.py"],
      "env": {
        "ANTHROPIC_API_KEY": "sua-chave"
      }
    }
  }
}
```

---

## Exemplo funcional — MCP Server em TypeScript

```typescript
// npm install @modelcontextprotocol/sdk@1.8.0
// Verificar versão mais recente no npm

import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";

const server = new Server(
  { name: "meu-agente-ts", version: "1.0.0" },
  { capabilities: { tools: {} } }
);

// Listar tools disponíveis
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: "somar",
      description: "Soma dois números",
      inputSchema: {
        type: "object",
        properties: {
          a: { type: "number", description: "Primeiro número" },
          b: { type: "number", description: "Segundo número" },
        },
        required: ["a", "b"],
      },
    },
  ],
}));

// Executar tool
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  if (name === "somar") {
    const resultado = (args?.a as number) + (args?.b as number);
    return {
      content: [{ type: "text", text: `Resultado: ${resultado}` }],
    };
  }

  throw new Error(`Tool desconhecida: ${name}`);
});

// Iniciar com transporte stdio
const transport = new StdioServerTransport();
await server.connect(transport);
```

## MCP com transporte SSE (servidor remoto / HTTP)

```python
# Para expor o MCP via HTTP (agentes remotos, APIs)
# pip install mcp==1.3.0 starlette==0.41.0 uvicorn==0.32.0

from mcp.server.sse import SseServerTransport
from starlette.applications import Starlette
from starlette.routing import Route
import uvicorn

sse = SseServerTransport("/messages/")

async def handle_sse(request):
    async with sse.connect_sse(request.scope, request.receive, request._send) as streams:
        await app.run(streams[0], streams[1], app.create_initialization_options())

starlette_app = Starlette(routes=[
    Route("/sse", endpoint=handle_sse),
    Route("/messages/", endpoint=sse.handle_post_message)
])

uvicorn.run(starlette_app, host="0.0.0.0", port=8000)
```

## Armadilhas MCP

- **stdio vs SSE** — stdio é para uso local (Claude Code/Desktop); SSE é para servidores remotos
- **Tratamento de erros** — sempre retorne erros via `types.TextContent` com mensagem clara, nunca deixe exceções não tratadas
- **Autenticação** — MCP não tem auth embutida; para SSE remoto, adicione middleware de auth (JWT, API key)
- **Timeout** — tools lentas precisam de timeout explícito; o Claude pode cancelar chamadas longas
- **Versão do protocolo** — sempre verifique compatibilidade entre versão do SDK e versão do Claude sendo usado
