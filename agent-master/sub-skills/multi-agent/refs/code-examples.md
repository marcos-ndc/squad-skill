# Exemplos de Código — 5 Padrões Multi-Agente

> Todos os exemplos usam versões pinadas. Verificar versões mais recentes no PyPI antes de usar em produção.

---

## Seção 1 — Padrão Supervisor

```python
# pip install langgraph==0.2.28 langchain-anthropic==0.2.4
# Verificar versões mais recentes no PyPI

from typing import TypedDict, Annotated, Literal
from langgraph.graph import StateGraph, END
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, AIMessage, SystemMessage
import operator

llm = ChatAnthropic(model="claude-haiku-4-5-20251001")  # use o modelo mais recente

class EstadoSupervisor(TypedDict):
    mensagens: Annotated[list, operator.add]
    proximo: str        # qual worker chamar
    resultado_final: str

WORKERS = ["pesquisador", "redator", "revisor"]

# Supervisor — decide qual worker chamar
def supervisor(state: EstadoSupervisor) -> EstadoSupervisor:
    historico = "\n".join([m.content for m in state["mensagens"]])
    resp = llm.invoke([
        SystemMessage(content=f"""Você é um supervisor. Workers disponíveis: {WORKERS}.
        Analise o histórico e decida qual worker chamar a seguir.
        Responda APENAS com o nome do worker ou 'FINALIZAR' se o trabalho estiver completo."""),
        HumanMessage(content=f"Histórico:\n{historico}")
    ])
    decisao = resp.content.strip().lower()
    if "finalizar" in decisao or not any(w in decisao for w in WORKERS):
        return {"mensagens": [], "proximo": "FINALIZAR", "resultado_final": historico}
    proximo = next(w for w in WORKERS if w in decisao)
    return {"mensagens": [], "proximo": proximo, "resultado_final": ""}

# Workers especializados
def pesquisador(state: EstadoSupervisor) -> EstadoSupervisor:
    pedido = state["mensagens"][0].content
    resp = llm.invoke([HumanMessage(content=f"Pesquise sobre: {pedido}. Seja factual e conciso.")])
    return {"mensagens": [AIMessage(content=f"[Pesquisador] {resp.content}")], "proximo": "", "resultado_final": ""}

def redator(state: EstadoSupervisor) -> EstadoSupervisor:
    contexto = "\n".join([m.content for m in state["mensagens"]])
    resp = llm.invoke([HumanMessage(content=f"Transforme em texto claro:\n{contexto}")])
    return {"mensagens": [AIMessage(content=f"[Redator] {resp.content}")], "proximo": "", "resultado_final": ""}

def revisor(state: EstadoSupervisor) -> EstadoSupervisor:
    contexto = "\n".join([m.content for m in state["mensagens"]])
    resp = llm.invoke([HumanMessage(content=f"Revise e melhore:\n{contexto}")])
    return {"mensagens": [AIMessage(content=f"[Revisor] {resp.content}")], "proximo": "", "resultado_final": ""}

# Roteamento condicional
def rotear(state: EstadoSupervisor) -> Literal["pesquisador", "redator", "revisor", "__end__"]:
    if state["proximo"] == "FINALIZAR":
        return END
    return state["proximo"]

# Montar o grafo
graph = StateGraph(EstadoSupervisor)
graph.add_node("supervisor", supervisor)
graph.add_node("pesquisador", pesquisador)
graph.add_node("redator", redator)
graph.add_node("revisor", revisor)

graph.set_entry_point("supervisor")
graph.add_conditional_edges("supervisor", rotear)
graph.add_edge("pesquisador", "supervisor")
graph.add_edge("redator", "supervisor")
graph.add_edge("revisor", "supervisor")

agente_supervisor = graph.compile()

# Executar
resultado = agente_supervisor.invoke({
    "mensagens": [HumanMessage(content="Explique o que é LangGraph em 3 parágrafos")],
    "proximo": "",
    "resultado_final": ""
})
print(resultado["resultado_final"])
```

---

## Seção 2 — Padrão Pipeline

```python
# pip install langgraph==0.2.28 langchain-anthropic==0.2.4
# Verificar versões mais recentes no PyPI

from typing import TypedDict
from langgraph.graph import StateGraph, END
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage

llm = ChatAnthropic(model="claude-haiku-4-5-20251001")

class EstadoPipeline(TypedDict):
    topico: str
    pesquisa: str
    analise: str
    artigo: str
    artigo_revisado: str

# Etapa 1 — Pesquisa
def etapa_pesquisa(state: EstadoPipeline) -> EstadoPipeline:
    resp = llm.invoke([HumanMessage(content=f"Pesquise sobre '{state['topico']}'. Liste 5 fatos principais.")])
    return {"pesquisa": resp.content}

# Etapa 2 — Análise
def etapa_analise(state: EstadoPipeline) -> EstadoPipeline:
    resp = llm.invoke([HumanMessage(content=f"Analise criticamente:\n{state['pesquisa']}")])
    return {"analise": resp.content}

# Etapa 3 — Redação
def etapa_redacao(state: EstadoPipeline) -> EstadoPipeline:
    contexto = f"Pesquisa:\n{state['pesquisa']}\n\nAnálise:\n{state['analise']}"
    resp = llm.invoke([HumanMessage(content=f"Escreva um artigo com base em:\n{contexto}")])
    return {"artigo": resp.content}

# Etapa 4 — Revisão
def etapa_revisao(state: EstadoPipeline) -> EstadoPipeline:
    resp = llm.invoke([HumanMessage(content=f"Revise e melhore este artigo:\n{state['artigo']}")])
    return {"artigo_revisado": resp.content}

# Montar pipeline
graph = StateGraph(EstadoPipeline)
graph.add_node("pesquisa", etapa_pesquisa)
graph.add_node("analise", etapa_analise)
graph.add_node("redacao", etapa_redacao)
graph.add_node("revisao", etapa_revisao)

graph.set_entry_point("pesquisa")
graph.add_edge("pesquisa", "analise")
graph.add_edge("analise", "redacao")
graph.add_edge("redacao", "revisao")
graph.add_edge("revisao", END)

pipeline = graph.compile()

resultado = pipeline.invoke({"topico": "Agentes de IA em 2025", "pesquisa": "", "analise": "", "artigo": "", "artigo_revisado": ""})
print(resultado["artigo_revisado"])
```

---

## Seção 3 — Padrão Hierárquico

```python
# pip install langgraph==0.2.28 langchain-anthropic==0.2.4
# Verificar versões mais recentes no PyPI

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, AIMessage
import operator

llm = ChatAnthropic(model="claude-haiku-4-5-20251001")

# Estado compartilhado top-level
class EstadoMestre(TypedDict):
    pedido: str
    mensagens: Annotated[list, operator.add]
    dominio: str  # qual sub-equipe foi acionada

# Supervisor mestre — roteia para a sub-equipe certa
def supervisor_mestre(state: EstadoMestre) -> EstadoMestre:
    resp = llm.invoke([
        HumanMessage(content=f"""Identifique o domínio do pedido: "{state['pedido']}"
        Responda com apenas uma palavra: TECNICO, COMERCIAL ou SUPORTE""")
    ])
    dominio = resp.content.strip().upper()
    if dominio not in ["TECNICO", "COMERCIAL", "SUPORTE"]:
        dominio = "SUPORTE"
    return {"dominio": dominio, "mensagens": [AIMessage(content=f"Roteando para equipe: {dominio}")]}

# Sub-equipe técnica (tem seus próprios workers)
def supervisor_tecnico(state: EstadoMestre) -> EstadoMestre:
    resp = llm.invoke([HumanMessage(content=f"[Equipe Técnica] Responda: {state['pedido']}")])
    return {"mensagens": [AIMessage(content=f"[Técnico] {resp.content}")]}

def supervisor_comercial(state: EstadoMestre) -> EstadoMestre:
    resp = llm.invoke([HumanMessage(content=f"[Equipe Comercial] Responda: {state['pedido']}")])
    return {"mensagens": [AIMessage(content=f"[Comercial] {resp.content}")]}

def supervisor_suporte(state: EstadoMestre) -> EstadoMestre:
    resp = llm.invoke([HumanMessage(content=f"[Equipe Suporte] Responda: {state['pedido']}")])
    return {"mensagens": [AIMessage(content=f"[Suporte] {resp.content}")]}

def rotear_dominio(state: EstadoMestre):
    return {"TECNICO": "tecnico", "COMERCIAL": "comercial", "SUPORTE": "suporte"}.get(state["dominio"], "suporte")

graph = StateGraph(EstadoMestre)
graph.add_node("mestre", supervisor_mestre)
graph.add_node("tecnico", supervisor_tecnico)
graph.add_node("comercial", supervisor_comercial)
graph.add_node("suporte", supervisor_suporte)

graph.set_entry_point("mestre")
graph.add_conditional_edges("mestre", rotear_dominio)
graph.add_edge("tecnico", END)
graph.add_edge("comercial", END)
graph.add_edge("suporte", END)

sistema = graph.compile()
resultado = sistema.invoke({"pedido": "Meu sistema está dando erro 500", "mensagens": [], "dominio": ""})
for msg in resultado["mensagens"]:
    print(msg.content)
```

---

## Seção 4 — Padrão Swarm (handoffs)

```python
# pip install langgraph==0.2.28 langchain-anthropic==0.2.4
# Verificar versões mais recentes no PyPI

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, AIMessage
import operator

llm = ChatAnthropic(model="claude-haiku-4-5-20251001")

class EstadoSwarm(TypedDict):
    mensagens: Annotated[list, operator.add]
    agente_atual: str
    rodadas: int

LIMITE_RODADAS = 6

def agente_otimista(state: EstadoSwarm) -> EstadoSwarm:
    contexto = "\n".join([m.content for m in state["mensagens"][-3:]])
    resp = llm.invoke([
        HumanMessage(content=f"""Você é um agente OTIMISTA em um debate.
        Contexto recente: {contexto}
        Dê sua perspectiva positiva em 2 frases. Seja específico.""")
    ])
    return {
        "mensagens": [AIMessage(content=f"[Otimista] {resp.content}")],
        "agente_atual": "critico",
        "rodadas": state["rodadas"] + 1
    }

def agente_critico(state: EstadoSwarm) -> EstadoSwarm:
    contexto = "\n".join([m.content for m in state["mensagens"][-3:]])
    resp = llm.invoke([
        HumanMessage(content=f"""Você é um agente CRÍTICO em um debate.
        Contexto recente: {contexto}
        Aponte riscos e limitações em 2 frases. Seja construtivo.""")
    ])
    return {
        "mensagens": [AIMessage(content=f"[Crítico] {resp.content}")],
        "agente_atual": "sintetizador" if state["rodadas"] >= 4 else "otimista",
        "rodadas": state["rodadas"] + 1
    }

def agente_sintetizador(state: EstadoSwarm) -> EstadoSwarm:
    debate = "\n".join([m.content for m in state["mensagens"]])
    resp = llm.invoke([
        HumanMessage(content=f"Sintetize este debate em uma conclusão equilibrada:\n{debate}")
    ])
    return {
        "mensagens": [AIMessage(content=f"[Síntese Final] {resp.content}")],
        "agente_atual": "FIM",
        "rodadas": state["rodadas"] + 1
    }

def rotear_swarm(state: EstadoSwarm):
    if state["rodadas"] >= LIMITE_RODADAS or state["agente_atual"] == "FIM":
        return END
    return state["agente_atual"]

graph = StateGraph(EstadoSwarm)
graph.add_node("otimista", agente_otimista)
graph.add_node("critico", agente_critico)
graph.add_node("sintetizador", agente_sintetizador)

graph.set_entry_point("otimista")
graph.add_conditional_edges("otimista", rotear_swarm)
graph.add_conditional_edges("critico", rotear_swarm)
graph.add_conditional_edges("sintetizador", rotear_swarm)

swarm = graph.compile()
resultado = swarm.invoke({
    "mensagens": [HumanMessage(content="Devemos migrar nosso sistema para microserviços?")],
    "agente_atual": "otimista",
    "rodadas": 0
})
for msg in resultado["mensagens"][-3:]:
    print(msg.content)
```

---

## Seção 5 — Padrão Paralelo

```python
# pip install langgraph==0.2.28 langchain-anthropic==0.2.4
# Verificar versões mais recentes no PyPI

import asyncio
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, AIMessage
import operator

llm = ChatAnthropic(model="claude-haiku-4-5-20251001")

class EstadoParalelo(TypedDict):
    texto: str
    resultados: Annotated[list, operator.add]
    resumo_final: str

# Agentes que rodam em paralelo (funções async)
async def analisar_sentimento(texto: str) -> str:
    resp = await llm.ainvoke([HumanMessage(content=f"Analise o sentimento (positivo/negativo/neutro) e justifique em 1 frase:\n{texto}")])
    return f"Sentimento: {resp.content}"

async def extrair_topicos(texto: str) -> str:
    resp = await llm.ainvoke([HumanMessage(content=f"Liste os 3 tópicos principais em formato bullet:\n{texto}")])
    return f"Tópicos: {resp.content}"

async def calcular_complexidade(texto: str) -> str:
    resp = await llm.ainvoke([HumanMessage(content=f"Avalie a complexidade técnica (baixa/média/alta) e explique em 1 frase:\n{texto}")])
    return f"Complexidade: {resp.content}"

# Node que executa os 3 agentes em paralelo
async def analisar_em_paralelo(state: EstadoParalelo) -> EstadoParalelo:
    texto = state["texto"]
    # asyncio.gather executa todas as chamadas simultaneamente
    sentimento, topicos, complexidade = await asyncio.gather(
        analisar_sentimento(texto),
        extrair_topicos(texto),
        calcular_complexidade(texto)
    )
    return {
        "resultados": [sentimento, topicos, complexidade],
        "resumo_final": ""
    }

# Node que agrega os resultados
def agregar_resultados(state: EstadoParalelo) -> EstadoParalelo:
    contexto = "\n".join(state["resultados"])
    resp = llm.invoke([HumanMessage(content=f"Crie um resumo executivo com base nestas análises:\n{contexto}")])
    return {"resumo_final": resp.content, "resultados": []}

graph = StateGraph(EstadoParalelo)
graph.add_node("paralelo", analisar_em_paralelo)
graph.add_node("agregador", agregar_resultados)

graph.set_entry_point("paralelo")
graph.add_edge("paralelo", "agregador")
graph.add_edge("agregador", END)

pipeline_paralelo = graph.compile()

# Executar (async)
async def main():
    resultado = await pipeline_paralelo.ainvoke({
        "texto": "LangGraph é um framework para construir agentes de IA com grafos de estado. É complexo mas poderoso.",
        "resultados": [],
        "resumo_final": ""
    })
    print(resultado["resumo_final"])

asyncio.run(main())
```
