---
name: frameworks
description: Seleção, comparação e deep-dive de frameworks de agentes de IA — LangGraph, CrewAI, AutoGen, MCP, Pydantic AI, Agno, Mastra e Vercel AI SDK.
---

# Sub-skill: Frameworks de Agentes

> Carregada automaticamente pela skill mestra `agent-master` quando o pedido envolve escolha ou uso de um framework específico de agentes.

## Escopo

Ajudar a escolher o framework certo para cada problema e dominar seu uso com código funcional. Cobre 7 frameworks com deep-dive em arquivos de referência dedicados.

## Matriz de decisão rápida

```
Precisa de grafo de estados complexo + Python?        → LangGraph
Precisa de agentes com "papéis" (role-based)?         → CrewAI
Precisa de conversação multi-agente humano-AI?        → AutoGen
Precisa de integração nativa com Claude + MCP?        → MCP + Claude SDK
Precisa de validação forte de outputs (JSON Schema)?  → Pydantic AI
Precisa de agentes leves e rápidos em Python?         → Agno
Precisa de agentes no ecossistema Node/TypeScript?    → Mastra / Vercel AI SDK
```

## Arquivos de referência

Carregue apenas o(s) arquivo(s) do framework relevante:

- `refs/langgraph.md` — StateGraph, nodes, edges, checkpointer, human-in-the-loop
- `refs/crewai-autogen.md` — CrewAI (crews, tasks, roles), AutoGen (conversational), OpenAI Swarm
- `refs/mcp.md` — protocolo MCP, servidores, tools, integração nativa Claude SDK
- `refs/pydantic-agno.md` — Pydantic AI (structured outputs, validators), Agno (agentes leves)

## Como agir

1. Use a matriz de decisão para identificar o framework ideal
2. Justifique a escolha com 2-3 razões objetivas
3. Carregue o arquivo de referência do framework escolhido
4. Gere código funcional completo com versões pinadas
5. Siga o template de output da skill mestra: diagnóstico → arquitetura → código → pontos de atenção
