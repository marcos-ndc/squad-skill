# CrewAI, AutoGen e OpenAI Swarm

---

## CrewAI — Agentes com papéis (role-based)

> Versão de referência: `crewai==0.80.0` — verificar versão mais recente em https://pypi.org/project/crewai/

### Quando usar CrewAI
- Agentes com **papéis bem definidos** (pesquisador, redator, revisor)
- Workflows com **tarefas sequenciais ou paralelas** entre especialistas
- Equipes de agentes com **hierarquia clara**
- Quando precisa de resultado final **processado por múltiplos agentes em ordem**

### Conceitos

```
Agent   → agente com papel, objetivo e ferramentas definidos
Task    → tarefa com descrição, agente responsável e output esperado
Crew    → equipe de agentes com um processo (sequential ou hierarchical)
Tool    → ferramenta que o agente pode usar (web search, código, etc.)
```

### Exemplo funcional — Equipe de pesquisa e redação

```python
# pip install crewai==0.80.0 crewai-tools==0.17.0
# Verificar versões mais recentes no PyPI

from crewai import Agent, Task, Crew, Process
from crewai_tools import SerperDevTool  # ferramenta de busca web

# Ferramenta de busca
search_tool = SerperDevTool()

# 1. Definir os agentes com seus papéis
researcher = Agent(
    role="Pesquisador Sênior",
    goal="Encontrar informações precisas e atualizadas sobre o tópico solicitado",
    backstory="Especialista em pesquisa com habilidade de encontrar fontes confiáveis.",
    tools=[search_tool],
    verbose=True,
    llm="claude-haiku-4-5-20251001"  # use o modelo mais recente disponível
)

writer = Agent(
    role="Redator Técnico",
    goal="Transformar pesquisas em conteúdo claro e bem estruturado",
    backstory="Escritor com experiência em comunicação técnica e didática.",
    verbose=True,
    llm="claude-haiku-4-5-20251001"
)

reviewer = Agent(
    role="Revisor de Qualidade",
    goal="Garantir precisão factual e clareza do conteúdo final",
    backstory="Editor crítico com foco em precisão e clareza.",
    verbose=True,
    llm="claude-haiku-4-5-20251001"
)

# 2. Definir as tarefas
research_task = Task(
    description="Pesquise sobre {topic}. Colete fatos, dados e exemplos práticos.",
    expected_output="Relatório de pesquisa com 5+ pontos principais e fontes.",
    agent=researcher
)

writing_task = Task(
    description="Com base na pesquisa, escreva um artigo técnico claro sobre {topic}.",
    expected_output="Artigo de 500 palavras com introdução, desenvolvimento e conclusão.",
    agent=writer,
    context=[research_task]  # depende da pesquisa
)

review_task = Task(
    description="Revise o artigo, corrija imprecisões e melhore a clareza.",
    expected_output="Artigo final revisado e aprovado.",
    agent=reviewer,
    context=[writing_task]
)

# 3. Montar a equipe
crew = Crew(
    agents=[researcher, writer, reviewer],
    tasks=[research_task, writing_task, review_task],
    process=Process.sequential,  # ou Process.hierarchical para hierarquia
    verbose=True
)

# 4. Executar
result = crew.kickoff(inputs={"topic": "Sistemas multi-agente com LLMs"})
print(result.raw)
```

### Armadilhas CrewAI
- **Context window** — cada agente recebe o output dos anteriores; tasks longas podem estourar o contexto
- **Ferramentas compartilhadas** — instâncias de tools são compartilhadas; cuidado com estado mutável
- **Process.hierarchical** — requer um `manager_agent` definido; não é automático
- **Custo** — cada task é uma chamada ao LLM; equipes grandes têm custo proporcional

---

## AutoGen — Conversação multi-agente

> Versão de referência: `pyautogen==0.3.1` — verificar versão mais recente em https://pypi.org/project/pyautogen/

### Quando usar AutoGen
- Agentes que precisam **conversar entre si** para chegar a um resultado
- Cenários com **humano no loop** em conversas com agentes
- Sistemas onde a **solução emerge do diálogo** (não de tarefas pré-definidas)
- Código que precisa ser gerado, executado e corrigido em loop

### Exemplo funcional — Agente que gera e revisa código

```python
# pip install pyautogen==0.3.1
# Verificar versão mais recente no PyPI

import autogen

config_list = [
    {
        "model": "claude-haiku-4-5-20251001",  # use o modelo mais recente
        "api_key": "sua-chave-anthropic",
        "api_type": "anthropic"
    }
]

llm_config = {
    "config_list": config_list,
    "temperature": 0
}

# Agente assistente (gera código)
assistant = autogen.AssistantAgent(
    name="Desenvolvedor",
    llm_config=llm_config,
    system_message="Você é um desenvolvedor Python sênior. Escreva código limpo e com testes."
)

# Agente revisor
reviewer = autogen.AssistantAgent(
    name="Revisor",
    llm_config=llm_config,
    system_message="Você revisa código Python. Aponte problemas de segurança, performance e legibilidade."
)

# Proxy humano — representa o usuário na conversa (ou executa código automaticamente)
user_proxy = autogen.UserProxyAgent(
    name="Usuario",
    human_input_mode="NEVER",  # "ALWAYS" para input manual, "TERMINATE" para pedir só no fim
    max_consecutive_auto_reply=5,
    code_execution_config={"work_dir": "/tmp/autogen", "use_docker": False},
    is_termination_msg=lambda x: "APROVADO" in x.get("content", "")
)

# Iniciar conversa em grupo
groupchat = autogen.GroupChat(
    agents=[user_proxy, assistant, reviewer],
    messages=[],
    max_round=10
)
manager = autogen.GroupChatManager(groupchat=groupchat, llm_config=llm_config)

# Disparar a conversa
user_proxy.initiate_chat(
    manager,
    message="Crie uma função Python para validar CPF brasileiro com testes unitários."
)
```

### Armadilhas AutoGen
- **Loops infinitos** — defina sempre `max_consecutive_auto_reply` e `is_termination_msg`
- **Execução de código** — `code_execution_config` executa código real; use Docker em produção
- **Custo não previsível** — conversas podem ter muitas rodadas; monitore tokens gastos
- **human_input_mode="ALWAYS"** — bloqueia execução aguardando input; não use em produção

---

## OpenAI Swarm — Handoffs entre agentes

> Versão de referência: `openai-swarm==0.1.0` — verificar versão mais recente em https://github.com/openai/swarm

### Quando usar Swarm
- Agentes que **transferem o controle** para outro agente especializado (handoffs)
- Fluxos onde o agente inicial não sabe qual especialista chamar até ver o pedido
- Arquitetura de **triagem → especialista**

### Exemplo funcional — Central de atendimento com triagem

```python
# pip install openai-swarm==0.1.0
# Verificar versão mais recente no GitHub
# Nota: Swarm é experimental — para produção, prefira LangGraph ou CrewAI

from swarm import Swarm, Agent

client = Swarm()

# Agente de triagem
def route_to_specialist(topic: str) -> Agent:
    """Transfere para o especialista correto"""
    if "técnico" in topic.lower() or "bug" in topic.lower():
        return tech_support
    elif "financeiro" in topic.lower() or "pagamento" in topic.lower():
        return financial_support
    return general_support

triage_agent = Agent(
    name="Triagem",
    instructions="Identifique o tipo de solicitação e transfira para o especialista correto.",
    functions=[route_to_specialist]
)

tech_support = Agent(
    name="Suporte Técnico",
    instructions="Resolva problemas técnicos com clareza e passos detalhados."
)

financial_support = Agent(
    name="Suporte Financeiro",
    instructions="Resolva questões financeiras com precisão e empatia."
)

general_support = Agent(
    name="Suporte Geral",
    instructions="Responda perguntas gerais de forma amigável."
)

# Executar
response = client.run(
    agent=triage_agent,
    messages=[{"role": "user", "content": "Tenho um bug no meu pagamento"}]
)
print(response.messages[-1]["content"])
```

### Armadilhas Swarm
- **Experimental** — não use em produção sem wrapper de resiliência; prefira LangGraph para produção
- **Apenas OpenAI** — Swarm usa a API OpenAI diretamente; para Claude, adapte ou use LangGraph
- **Sem memória** — cada chamada é stateless; implemente memória externamente se necessário
