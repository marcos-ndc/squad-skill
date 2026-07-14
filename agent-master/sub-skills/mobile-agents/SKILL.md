---
name: mobile-agents
description: Integração de agentes de IA em apps React Native / Expo — streaming SSE, UX patterns para agentes, e arquitetura Expo + FastAPI + LLM.
---

# Sub-skill: Agentes em Mobile (React Native / Expo)

> Carregada automaticamente pela skill mestra `agent-master` quando o pedido envolve agentes em apps mobile com React Native ou Expo.

## Escopo

Integração de agentes de IA em apps móveis com Expo/React Native. Cobre streaming de tokens, UX patterns específicos para agentes, e arquitetura completa do app até o backend de agente.

## Arquitetura padrão recomendada

```
Expo App (React Native)
    ↓ HTTP/SSE (JWT)
FastAPI Backend (agente)
    ↓ API
LLM Provider (Claude / OpenAI)
```

## Arquivos de referência

- `refs/streaming.md` — **SEMPRE carregar**: SSE com FastAPI + Expo, streaming progressivo, retry e cancelamento
- `refs/ux-patterns.md` — carregar quando o pedido envolver UI, UX, indicadores de status do agente
- `refs/expo-integration.md` — carregar para arquitetura completa de integração Expo ↔ backend de agente

## Como agir

1. Sempre carregue `refs/streaming.md` — é o requisito técnico base de qualquer agente mobile
2. Carregue os demais refs conforme o foco do pedido
3. Use exemplos genéricos (não específicos de nenhum projeto)
4. Versões pinadas com nota de "verificar versão mais recente"
5. Siga o template de output da skill mestra: diagnóstico → arquitetura → código → pontos de atenção
