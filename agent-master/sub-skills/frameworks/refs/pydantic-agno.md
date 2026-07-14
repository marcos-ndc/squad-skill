# Pydantic AI e Agno

---

## Pydantic AI — Agentes com validação forte de outputs

> Versão de referência: `pydantic-ai==0.0.46` — verificar versão mais recente em https://pypi.org/project/pydantic-ai/

### Quando usar Pydantic AI
- Precisar de **outputs estruturados e validados** (JSON Schema, TypedDict, Pydantic models)
- Agentes que precisam de **injeção de dependências** (banco de dados, APIs externas)
- **Type safety** end-to-end em Python com mypy/pyright
- Quando alucinação em campos obrigatórios é inaceitável

### Conceitos

```
Agent       → agente com model, system prompt e tools definidos
RunContext  → contexto com dependências injetadas (deps)
result_type → Pydantic model que valida e parseia o output do LLM
Tool        → função decorada com @agent.tool que o LLM pode chamar
```

### Exemplo funcional — Agente de extração de dados estruturados

```python
# pip install pydantic-ai==0.0.46 pydantic==2.9.0
# Verificar versões mais recentes no PyPI

from pydantic import BaseModel, Field
from pydantic_ai import Agent, RunContext
from pydantic_ai.models.anthropic import AnthropicModel
from dataclasses import dataclass
from typing import Optional
import httpx

# 1. Definir o schema de output — o LLM DEVE retornar este formato
class ProdutoExtraido(BaseModel):
    nome: str = Field(description="Nome do produto")
    preco: float = Field(description="Preço em reais", ge=0)
    categoria: str = Field(description="Categoria do produto")
    disponivel: bool = Field(description="Se está disponível em estoque")
    descricao: Optional[str] = Field(default=None, description="Descrição curta")

# 2. Definir as dependências injetadas
@dataclass
class DependenciasAgente:
    http_client: httpx.AsyncClient
    api_key: str

# 3. Criar o agente com tipo de resultado validado
model = AnthropicModel("claude-haiku-4-5-20251001")  # use o modelo mais recente

agente_extrator = Agent(
    model=model,
    result_type=ProdutoExtraido,  # Pydantic valida automaticamente
    deps_type=DependenciasAgente,
    system_prompt="""
    Você é um especialista em extração de dados de produtos.
    Extraia as informações do texto e retorne no formato estruturado.
    Se um campo não estiver disponível, use null.
    """
)

# 4. Adicionar tools com acesso às dependências
@agente_extrator.tool
async def buscar_categoria(ctx: RunContext[DependenciasAgente], nome_produto: str) -> str:
    """Busca a categoria oficial do produto em uma API"""
    resp = await ctx.deps.http_client.get(
        f"https://api.exemplo.com/categorias?q={nome_produto}",
        headers={"Authorization": f"Bearer {ctx.deps.api_key}"}
    )
    return resp.json().get("categoria", "Geral")

# 5. Executar o agente
async def extrair_produto(texto: str) -> ProdutoExtraido:
    async with httpx.AsyncClient() as client:
        deps = DependenciasAgente(http_client=client, api_key="sua-api-key")
        result = await agente_extrator.run(texto, deps=deps)
        return result.data  # já é um ProdutoExtraido validado

# Uso
import asyncio

texto = """
Tênis Nike Air Max 270 - R$ 599,90
Disponível em estoque. Ideal para corrida e uso casual.
"""

produto = asyncio.run(extrair_produto(texto))
print(f"Nome: {produto.nome}")
print(f"Preço: R$ {produto.preco:.2f}")
print(f"Disponível: {produto.disponivel}")
```

### Validação com retentativas automáticas

```python
from pydantic_ai import Agent
from pydantic import BaseModel, field_validator

class AnaliseFinanceira(BaseModel):
    receita: float
    despesa: float
    lucro: float

    @field_validator("lucro")
    @classmethod
    def lucro_deve_ser_correto(cls, v, info):
        # Pydantic AI vai retentar automaticamente se a validação falhar
        expected = info.data["receita"] - info.data["despesa"]
        if abs(v - expected) > 0.01:
            raise ValueError(f"Lucro incorreto: {v} != {expected}")
        return v

agente = Agent(
    model="claude-haiku-4-5-20251001",
    result_type=AnaliseFinanceira,
    retries=3  # tenta até 3x se a validação falhar
)
```

### Armadilhas Pydantic AI
- **result_type complexo** — models com muitos campos opcionais tendem a alucinação; simplifique
- **retries** — retentativas geram custo adicional; monitore quantas ocorrem em produção
- **deps_type** — dependências são injetadas por chamada, não globalmente; crie instâncias eficientes
- **Versões** — Pydantic AI está em evolução rápida; sempre fixe a versão e teste antes de atualizar

---

## Agno — Agentes leves e rápidos em Python

> Versão de referência: `agno==1.2.6` — verificar versão mais recente em https://pypi.org/project/agno/

### Quando usar Agno
- Agentes **simples e rápidos** sem grafo de estados complexo
- **Multi-modal** — agentes que trabalham com texto, imagem e áudio
- Prototipação rápida antes de migrar para LangGraph/CrewAI
- Equipes de agentes com **interface limpa e baixo boilerplate**

### Exemplo funcional — Agente com ferramentas e memória

```python
# pip install agno==1.2.6 anthropic==0.40.0
# Verificar versões mais recentes no PyPI

from agno.agent import Agent
from agno.models.anthropic import Claude
from agno.tools.duckduckgo import DuckDuckGoTools
from agno.tools.calculator import CalculatorTools
from agno.memory.v2.db.sqlite import SqliteMemoryDb
from agno.memory.v2.memory import Memory
from agno.storage.agent.sqlite import SqliteAgentStorage

# Memória persistente em SQLite (use Postgres em produção)
memory = Memory(
    model=Claude(id="claude-haiku-4-5-20251001"),
    db=SqliteMemoryDb(table_name="memorias", db_file="agente.db")
)

# Storage de sessões
storage = SqliteAgentStorage(table_name="sessoes", db_file="agente.db")

# Criar agente com ferramentas
agente = Agent(
    name="Assistente Pesquisador",
    model=Claude(id="claude-haiku-4-5-20251001"),  # use o modelo mais recente
    tools=[DuckDuckGoTools(), CalculatorTools()],
    memory=memory,
    storage=storage,
    description="Assistente especializado em pesquisa e análise",
    instructions=[
        "Sempre cite as fontes das informações encontradas",
        "Se calcular algo, mostre os passos",
        "Lembre-se de conversas anteriores com o usuário"
    ],
    markdown=True,
    show_tool_calls=True,  # mostra quais tools foram usadas
    add_history_to_messages=True,  # inclui histórico de sessão
    num_history_runs=5  # últimas 5 interações na memória de curto prazo
)

# Usar o agente (mantém sessão entre chamadas com session_id)
agente.print_response(
    "Qual é a taxa de câmbio atual do dólar para o real?",
    session_id="usuario-123",
    user_id="marcos"
)
```

### Exemplo — Equipe de agentes Agno

```python
from agno.agent import Agent
from agno.team import Team
from agno.models.anthropic import Claude

pesquisador = Agent(
    name="Pesquisador",
    role="Pesquisa informações atualizadas",
    model=Claude(id="claude-haiku-4-5-20251001"),
    tools=[DuckDuckGoTools()],
)

analista = Agent(
    name="Analista",
    role="Analisa dados e extrai insights",
    model=Claude(id="claude-haiku-4-5-20251001"),
)

# Equipe com modo de roteamento
equipe = Team(
    name="Equipe de Pesquisa",
    mode="route",  # "route" (um agente por vez) ou "coordinate" (colaborativo)
    model=Claude(id="claude-haiku-4-5-20251001"),
    members=[pesquisador, analista],
    instructions=["Colabore para dar a melhor resposta possível"],
    markdown=True
)

equipe.print_response("Analise as tendências de IA em 2025")
```

### Comparativo Pydantic AI vs Agno

| Critério | Pydantic AI | Agno |
|---|---|---|
| Foco principal | Output validado e type-safe | Simplicidade e velocidade |
| Boilerplate | Médio (schemas obrigatórios) | Baixo (começa em 5 linhas) |
| Validação de output | Nativa e forte (Pydantic) | Básica |
| Multi-modal | Não nativo | Sim (texto, imagem, áudio) |
| Memória built-in | Não | Sim (SQLite/Postgres) |
| Produção | Sim (com retries e validação) | Sim (com storage persistente) |
| Curva de aprendizado | Média | Baixa |
| Ideal para | Extração de dados, APIs tipadas | Prototipação, assistentes, chatbots |

### Armadilhas Agno
- **SQLite em produção** — use `PostgresAgentStorage` e `PostgresMemoryDb` em produção
- **mode="coordinate"** — pode gerar muitas chamadas de LLM; monitore custo
- **show_tool_calls=True** — útil em dev, desative em produção para evitar vazamento de info
- **Versões** — Agno (antes phidata) muda APIs frequentemente; fixe a versão
