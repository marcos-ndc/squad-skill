# LangGraph — Deep Dive

> Versão de referência: `langgraph==0.2.28` — verificar versão mais recente em https://pypi.org/project/langgraph/

## Quando usar LangGraph

- Agentes com **fluxo de estados complexo** (múltiplos caminhos, loops, condicionais)
- Necessidade de **checkpointing** (pausar e retomar um agente)
- **Human-in-the-loop** — pedir aprovação humana em etapas críticas
- Sistemas **multi-agente com supervisão** (um agente coordena outros)
- Python como linguagem principal

## Conceitos fundamentais

```
StateGraph  → o grafo de estados do agente
State       → o estado compartilhado entre todos os nodes
Node        → uma função que recebe e transforma o state
Edge        → conexão entre nodes (fixa ou condicional)
Checkpointer→ persiste o state entre execuções (memória)
```

## Exemplo funcional — Agente de pesquisa com 3 nodes

```python
# Requer: pip install langgraph==0.2.28 langchain-anthropic==0.2.4
# Verificar versões mais recentes no PyPI

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.memory import MemorySaver
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, AIMessage
import operator

# 1. Definir o State — compartilhado entre todos os nodes
class AgentState(TypedDict):
    messages: Annotated[list, operator.add]  # acumula mensagens
    research_done: bool
    final_answer: str

# 2. Inicializar o modelo
llm = ChatAnthropic(model="claude-haiku-4-5-20251001")  # use o modelo mais recente

# 3. Definir os nodes
def research_node(state: AgentState) -> AgentState:
    """Node 1: Pesquisa o tópico"""
    last_message = state["messages"][-1].content
    response = llm.invoke([
        HumanMessage(content=f"Pesquise sobre: {last_message}. Seja conciso.")
    ])
    return {
        "messages": [AIMessage(content=f"[Pesquisa] {response.content}")],
        "research_done": True,
        "final_answer": ""
    }

def analyze_node(state: AgentState) -> AgentState:
    """Node 2: Analisa os resultados da pesquisa"""
    research = state["messages"][-1].content
    response = llm.invoke([
        HumanMessage(content=f"Analise criticamente: {research}")
    ])
    return {
        "messages": [AIMessage(content=f"[Análise] {response.content}")],
        "research_done": True,
        "final_answer": ""
    }

def answer_node(state: AgentState) -> AgentState:
    """Node 3: Formula a resposta final"""
    all_context = "\n".join([m.content for m in state["messages"]])
    response = llm.invoke([
        HumanMessage(content=f"Com base nisso, responda de forma clara:\n{all_context}")
    ])
    return {
        "messages": [AIMessage(content=response.content)],
        "research_done": True,
        "final_answer": response.content
    }

# 4. Roteamento condicional
def should_analyze(state: AgentState) -> str:
    """Decide se vai para análise ou resposta direta"""
    if len(state["messages"]) > 2:
        return "answer"  # já tem contexto suficiente
    return "analyze"

# 5. Construir o grafo
def build_research_agent():
    graph = StateGraph(AgentState)

    # Adicionar nodes
    graph.add_node("research", research_node)
    graph.add_node("analyze", analyze_node)
    graph.add_node("answer", answer_node)

    # Definir o ponto de entrada
    graph.set_entry_point("research")

    # Edges condicionais
    graph.add_conditional_edges(
        "research",
        should_analyze,
        {
            "analyze": "analyze",
            "answer": "answer"
        }
    )
    graph.add_edge("analyze", "answer")
    graph.add_edge("answer", END)

    # Checkpointer para memória persistente
    checkpointer = MemorySaver()
    return graph.compile(checkpointer=checkpointer)

# 6. Usar o agente
agent = build_research_agent()

# thread_id permite retomar conversas anteriores
config = {"configurable": {"thread_id": "sessao-001"}}

result = agent.invoke(
    {"messages": [HumanMessage(content="O que é RAG em IA?")],
     "research_done": False,
     "final_answer": ""},
    config=config
)

print(result["final_answer"])
```

## Checkpointing — persistir estado entre sessões

```python
# Para persistir em banco de dados (produção):
# pip install langgraph-checkpoint-postgres==0.0.9
from langgraph.checkpoint.postgres import PostgresSaver

DB_URL = "postgresql://user:pass@localhost/agentdb"
checkpointer = PostgresSaver.from_conn_string(DB_URL)

# Retomar uma sessão anterior:
result = agent.invoke(
    {"messages": [HumanMessage(content="Continue a análise")]},
    config={"configurable": {"thread_id": "sessao-001"}}  # mesmo thread_id
)
```

## Human-in-the-loop — aprovação humana antes de agir

```python
from langgraph.graph import StateGraph, END, interrupt

def action_node(state: AgentState) -> AgentState:
    """Node que requer aprovação antes de executar"""
    proposed_action = "Vou deletar os arquivos antigos"

    # Pausa o agente e aguarda input humano
    approval = interrupt({"action": proposed_action, "confirm": "s/n"})

    if approval.get("confirm") == "s":
        # executa a ação
        return {"messages": [AIMessage(content="Ação executada.")], ...}
    else:
        return {"messages": [AIMessage(content="Ação cancelada.")], ...}

# Para retomar após a aprovação humana:
agent.invoke(
    Command(resume={"confirm": "s"}),  # input do humano
    config=config
)
```

## Armadilhas comuns

- **State mutável** — nunca mute o state diretamente; sempre retorne um novo dict
- **Loops infinitos** — sempre defina uma condição de saída clara para `END`
- **Checkpointer em produção** — `MemorySaver` é só para dev; use `PostgresSaver` em produção
- **Thread IDs** — use UUIDs únicos por usuário/sessão, não strings fixas
- **Modelos e versões** — `ChatAnthropic` e `ChatOpenAI` têm interfaces ligeiramente diferentes; teste ao trocar
