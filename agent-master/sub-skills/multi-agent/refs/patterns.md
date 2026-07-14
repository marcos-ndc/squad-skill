# Padrões Arquiteturais Multi-Agente

## Os 5 padrões — visão geral

```
1. Supervisor     → um agente coordena N workers especializados
2. Pipeline       → agentes em cadeia sequencial (A → B → C)
3. Hierárquico    → supervisor de supervisores (para sistemas grandes)
4. Swarm          → agentes peer-to-peer sem coordenador central
5. Paralelo       → N agentes executam ao mesmo tempo, resultados são agregados
```

---

## Padrão 1 — Supervisor

```
         ┌─────────────┐
         │  Supervisor │ ← decide quem chama
         └──────┬──────┘
    ┌──────────┬┴──────────┐
    ▼          ▼           ▼
┌───────┐  ┌───────┐  ┌───────┐
│Worker │  │Worker │  │Worker │
│  A    │  │  B    │  │  C    │
└───────┘  └───────┘  └───────┘
```

**Quando usar:**
- Tarefas que exigem especialistas diferentes para partes distintas
- O supervisor sabe qual worker chamar baseado no contexto
- Requer coordenação centralizada e decisão dinâmica

**Trade-offs:**
- ✅ Flexível — supervisor pode chamar workers em qualquer ordem
- ✅ Fácil de adicionar novos workers
- ❌ Supervisor é ponto único de falha
- ❌ Custo alto — toda chamada passa pelo supervisor

**Código:** ver `refs/code-examples.md` → Seção 1

---

## Padrão 2 — Pipeline

```
┌───────┐    ┌───────┐    ┌───────┐    ┌────────┐
│Agente │ →  │Agente │ →  │Agente │ →  │Output  │
│  A    │    │  B    │    │  C    │    │ Final  │
└───────┘    └───────┘    └───────┘    └────────┘
  (input)    (processa)   (refina)     (entrega)
```

**Quando usar:**
- Processo com etapas bem definidas e sempre na mesma ordem
- Output de cada etapa é necessário para a próxima
- Ex: Pesquisa → Análise → Redação → Revisão

**Trade-offs:**
- ✅ Simples de implementar e debugar
- ✅ Custo previsível (N chamadas fixas)
- ❌ Rígido — sem desvios condicionais
- ❌ Falha em qualquer etapa para todo o pipeline

**Código:** ver `refs/code-examples.md` → Seção 2

---

## Padrão 3 — Hierárquico

```
              ┌───────────────┐
              │  Supervisor   │  ← coordena supervisores
              │    Mestre     │
              └───────┬───────┘
         ┌────────────┴────────────┐
         ▼                         ▼
┌─────────────┐             ┌─────────────┐
│ Supervisor  │             │ Supervisor  │
│   Domínio A │             │   Domínio B │
└──────┬──────┘             └──────┬──────┘
   ┌───┴───┐                   ┌───┴───┐
   ▼       ▼                   ▼       ▼
Worker  Worker              Worker  Worker
```

**Quando usar:**
- Sistemas grandes com múltiplos domínios independentes
- Ex: E-commerce com supervisor de Vendas, supervisor de Logística, supervisor de Suporte
- Quando um único supervisor seria sobrecarregado

**Trade-offs:**
- ✅ Escala para sistemas complexos
- ✅ Isolamento entre domínios
- ❌ Latência alta (mais saltos de comunicação)
- ❌ Complexo de debugar

**Código:** ver `refs/code-examples.md` → Seção 3

---

## Padrão 4 — Swarm

```
┌───────┐ ←→ ┌───────┐
│Agente │     │Agente │
│  A    │     │  B    │
└───┬───┘     └───┬───┘
    │    ↘ ↙    │
    │   ┌───┐   │
    └──→│ C │←──┘
        └───┘
```

**Quando usar:**
- Nenhum agente sabe a solução completa; a resposta emerge da colaboração
- Agentes se especializam dinamicamente baseados no contexto
- Ex: debates entre agentes com perspectivas diferentes

**Trade-offs:**
- ✅ Robusto — sem ponto único de falha
- ✅ Emergente — solução pode ser melhor que qualquer agente isolado
- ❌ Difícil de controlar e prever
- ❌ Custo imprevisto — número de comunicações pode explodir

**Código:** ver `refs/code-examples.md` → Seção 4

---

## Padrão 5 — Paralelo

```
              ┌─────────────┐
              │ Orquestrador│
              └──────┬──────┘
    ┌─────────────────┼─────────────────┐
    ▼                 ▼                 ▼
┌───────┐         ┌───────┐         ┌───────┐
│Agente │         │Agente │         │Agente │
│  A    │         │  B    │         │  C    │
└───────┘         └───────┘         └───────┘
    │                 │                 │
    └─────────────────┼─────────────────┘
                      ▼
              ┌─────────────┐
              │  Agregador  │
              └─────────────┘
```

**Quando usar:**
- Tarefas independentes que podem rodar ao mesmo tempo
- Precisa de múltiplas perspectivas sobre o mesmo problema
- Ex: análise de sentimento em múltiplos idiomas simultaneamente

**Trade-offs:**
- ✅ Muito mais rápido que sequencial para tarefas independentes
- ✅ Resiliente — falha de um não para os outros
- ❌ Requer agregação cuidadosa dos resultados
- ❌ Custo total = soma de todos os agentes (sem economia)

**Código:** ver `refs/code-examples.md` → Seção 5

---

## Guia de seleção rápida

```
Tenho etapas fixas e sempre na mesma ordem?
  → Pipeline

Um agente precisa decidir quem fazer o trabalho?
  → Supervisor

Múltiplos domínios independentes com sub-equipes?
  → Hierárquico

Agentes colaboram sem coordenador, resposta emerge?
  → Swarm

Tarefas independentes que rodam ao mesmo tempo?
  → Paralelo
```
