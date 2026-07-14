---
name: multi-agent
description: Orquestração de sistemas com múltiplos agentes de IA — padrões arquiteturais, gestão de estado, memória compartilhada e comunicação inter-agente.
---

# Sub-skill: Orquestração Multi-Agente

> Carregada automaticamente pela skill mestra `agent-master` quando o pedido envolve múltiplos agentes colaborando.

## Escopo

Arquitetura e implementação de sistemas com 2+ agentes de IA trabalhando juntos. Cobre os 5 padrões arquiteturais, gestão de estado compartilhado, memória de curto e longo prazo, e comunicação inter-agente.

## Arquivos de referência

Carregue conforme necessidade:

- `refs/patterns.md` — **SEMPRE carregar**: os 5 padrões arquiteturais com diagramas e quando usar cada um
- `refs/memory.md` — carregar quando o pedido envolver estado compartilhado, memória persistente ou comunicação entre agentes
- `refs/code-examples.md` — carregar para gerar código funcional do padrão escolhido

## Como agir

1. Leia `refs/patterns.md` para identificar qual padrão arquitetural resolve o problema
2. Se houver estado compartilhado ou memória, leia `refs/memory.md`
3. Gere o código funcional completo com base em `refs/code-examples.md`
4. Siga o template de output da skill mestra: diagnóstico → arquitetura → código → pontos de atenção
