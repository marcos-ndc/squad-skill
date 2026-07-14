# Memória e Estado em Sistemas Multi-Agente

## Tipos de memória

```
Curto prazo  → contexto da sessão atual (em memória RAM)
               desaparece quando o processo termina
               ideal para: conversa atual, estado do workflow em andamento

Longo prazo  → persiste entre sessões (banco de dados)
               disponível para qualquer agente a qualquer momento
               ideal para: preferências do usuário, histórico, documentos
```

---

## Estado compartilhado — opções por contexto

### 1. In-memory (dev e MVPs simples)

```python
# Compartilhar estado via dicionário Python (não distribua entre processos)
from typing import TypedDict
from langgraph.graph import StateGraph

class EstadoCompartilhado(TypedDict):
    mensagens: list[str]
    resultado_pesquisa: str
    aprovado: bool
    tentativas: int

# Todos os nodes do grafo leem e escrevem neste estado
graph = StateGraph(EstadoCompartilhado)
```

**Quando usar:** desenvolvimento local, testes, MVPs de baixo tráfego  
**Limitação:** não funciona com múltiplos processos/workers

---

### 2. Redis (produção — estado de sessão)

```python
# pip install redis==5.2.0 pydantic==2.9.0
# Verificar versões mais recentes no PyPI

import redis
import json
from pydantic import BaseModel

class EstadoAgente(BaseModel):
    session_id: str
    etapa_atual: str
    dados_coletados: dict
    aprovado: bool = False

class EstadoRedis:
    def __init__(self, url: str = "redis://localhost:6379"):
        self.client = redis.from_url(url, decode_responses=True)
        self.ttl = 3600  # estado expira em 1 hora

    def salvar(self, session_id: str, estado: EstadoAgente) -> None:
        chave = f"agente:estado:{session_id}"
        self.client.setex(chave, self.ttl, estado.model_dump_json())

    def carregar(self, session_id: str) -> EstadoAgente | None:
        chave = f"agente:estado:{session_id}"
        dados = self.client.get(chave)
        if not dados:
            return None
        return EstadoAgente.model_validate_json(dados)

    def deletar(self, session_id: str) -> None:
        self.client.delete(f"agente:estado:{session_id}")

# Uso nos agentes
estado_db = EstadoRedis()

def agente_pesquisador(session_id: str, topico: str) -> str:
    # Carrega estado existente ou cria novo
    estado = estado_db.carregar(session_id) or EstadoAgente(
        session_id=session_id,
        etapa_atual="pesquisa",
        dados_coletados={}
    )
    # ... faz a pesquisa ...
    estado.dados_coletados["pesquisa"] = f"Resultado sobre {topico}"
    estado.etapa_atual = "analise"
    estado_db.salvar(session_id, estado)
    return estado.dados_coletados["pesquisa"]
```

**Quando usar:** múltiplos workers, estado de sessão, filas de tarefas  
**Limitação:** dados não persistem se Redis reiniciar sem configuração de persistência (use `appendonly yes`)

---

### 3. PostgreSQL (produção — estado durável)

```python
# pip install asyncpg==0.30.0 pydantic==2.9.0
# Verificar versões mais recentes no PyPI

import asyncpg
import json

# Schema SQL (executar uma vez):
SCHEMA = """
CREATE TABLE IF NOT EXISTS agente_estados (
    session_id TEXT PRIMARY KEY,
    dados JSONB NOT NULL,
    etapa TEXT NOT NULL,
    criado_em TIMESTAMPTZ DEFAULT NOW(),
    atualizado_em TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX IF NOT EXISTS idx_estados_etapa ON agente_estados(etapa);
"""

class EstadoPostgres:
    def __init__(self, dsn: str):
        self.dsn = dsn

    async def inicializar(self):
        self.pool = await asyncpg.create_pool(self.dsn, min_size=2, max_size=10)
        async with self.pool.acquire() as conn:
            await conn.execute(SCHEMA)

    async def salvar(self, session_id: str, dados: dict, etapa: str) -> None:
        async with self.pool.acquire() as conn:
            await conn.execute("""
                INSERT INTO agente_estados (session_id, dados, etapa)
                VALUES ($1, $2, $3)
                ON CONFLICT (session_id) DO UPDATE
                SET dados = $2, etapa = $3, atualizado_em = NOW()
            """, session_id, json.dumps(dados), etapa)

    async def carregar(self, session_id: str) -> dict | None:
        async with self.pool.acquire() as conn:
            row = await conn.fetchrow(
                "SELECT dados, etapa FROM agente_estados WHERE session_id = $1",
                session_id
            )
            if not row:
                return None
            return {"dados": json.loads(row["dados"]), "etapa": row["etapa"]}
```

**Quando usar:** estado crítico, auditoria, histórico longo prazo, compliance  
**Vantagem:** ACID, backup automático, consultas complexas, não perde dados

---

## Memória de longo prazo — Vector Store (semântica)

```python
# pip install pgvector==0.3.6 anthropic==0.40.0 asyncpg==0.30.0
# Verificar versões mais recentes no PyPI

import anthropic
import asyncpg
import json

# Schema SQL com pgvector:
SCHEMA_VECTOR = """
CREATE EXTENSION IF NOT EXISTS vector;
CREATE TABLE IF NOT EXISTS memorias_agente (
    id SERIAL PRIMARY KEY,
    user_id TEXT NOT NULL,
    conteudo TEXT NOT NULL,
    embedding vector(1536),  -- dimensão depende do modelo de embedding
    metadata JSONB DEFAULT '{}',
    criado_em TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX IF NOT EXISTS idx_memorias_user ON memorias_agente(user_id);
CREATE INDEX IF NOT EXISTS idx_memorias_embedding
    ON memorias_agente USING ivfflat (embedding vector_cosine_ops);
"""

class MemoriaSemantica:
    def __init__(self, dsn: str):
        self.dsn = dsn
        self.anthropic = anthropic.AsyncAnthropic()

    async def gerar_embedding(self, texto: str) -> list[float]:
        # Nota: Anthropic não tem API de embeddings ainda
        # Use OpenAI text-embedding-3-small ou Cohere embed-v3
        # Exemplo com OpenAI:
        from openai import AsyncOpenAI
        openai = AsyncOpenAI()
        resp = await openai.embeddings.create(
            input=texto,
            model="text-embedding-3-small"  # verificar modelo mais recente
        )
        return resp.data[0].embedding

    async def salvar_memoria(self, user_id: str, conteudo: str, metadata: dict = {}) -> None:
        embedding = await self.gerar_embedding(conteudo)
        async with (await asyncpg.create_pool(self.dsn)).acquire() as conn:
            await conn.execute("""
                INSERT INTO memorias_agente (user_id, conteudo, embedding, metadata)
                VALUES ($1, $2, $3::vector, $4)
            """, user_id, conteudo, json.dumps(embedding), json.dumps(metadata))

    async def buscar_memorias(self, user_id: str, consulta: str, top_k: int = 5) -> list[dict]:
        embedding = await self.gerar_embedding(consulta)
        async with (await asyncpg.create_pool(self.dsn)).acquire() as conn:
            rows = await conn.fetch("""
                SELECT conteudo, metadata,
                       1 - (embedding <=> $3::vector) AS similaridade
                FROM memorias_agente
                WHERE user_id = $1
                ORDER BY embedding <=> $3::vector
                LIMIT $2
            """, user_id, top_k, json.dumps(embedding))
            return [{"conteudo": r["conteudo"], "similaridade": r["similaridade"]} for r in rows]
```

---

## Comunicação inter-agente — Filas com BullMQ

```typescript
// npm install bullmq@5.26.0 ioredis@5.4.1
// Verificar versões mais recentes no npm

import { Queue, Worker, QueueEvents } from 'bullmq';
import IORedis from 'ioredis';

const connection = new IORedis({ host: 'localhost', port: 6379 });

// Agente Produtor — envia tarefas para a fila
const filaAgente = new Queue('tarefas-agente', { connection });

async function enviarTarefa(tipo: string, payload: object) {
    const job = await filaAgente.add(tipo, payload, {
        attempts: 3,           // retenta 3x em caso de falha
        backoff: { type: 'exponential', delay: 1000 },
        removeOnComplete: 100, // mantém últimos 100 jobs completados
        removeOnFail: 50       // mantém últimos 50 jobs com falha
    });
    return job.id;
}

// Agente Consumidor — processa tarefas da fila
const worker = new Worker('tarefas-agente', async (job) => {
    console.log(`Processando: ${job.name}`, job.data);

    if (job.name === 'pesquisar') {
        // chama o LLM para pesquisar
        const resultado = await chamarLLM(job.data.topico);
        return { resultado, processado_em: new Date() };
    }

    if (job.name === 'resumir') {
        const resumo = await chamarLLM(`Resuma: ${job.data.texto}`);
        return { resumo };
    }
}, { connection, concurrency: 5 }); // processa 5 tarefas simultaneamente

worker.on('completed', (job) => console.log(`✅ Job ${job.id} concluído`));
worker.on('failed', (job, err) => console.error(`❌ Job ${job?.id} falhou:`, err));
```

---

## Checkpointing — retomar workflows longos

```python
# Com LangGraph + PostgreSQL checkpointer
# pip install langgraph-checkpoint-postgres==0.0.9
# Verificar versão mais recente no PyPI

from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver
import asyncpg

async def criar_agente_com_checkpoint(dsn: str):
    async with AsyncPostgresSaver.from_conn_string(dsn) as checkpointer:
        await checkpointer.setup()  # cria as tabelas necessárias

        graph = build_meu_grafo()  # seu StateGraph
        agente = graph.compile(checkpointer=checkpointer)

        config = {"configurable": {"thread_id": "workflow-001"}}

        # Executa até onde conseguir
        resultado = await agente.ainvoke(estado_inicial, config=config)

        # Se der erro, na próxima execução com o mesmo thread_id
        # o agente retoma de onde parou automaticamente
        return resultado
```

## Tabela de decisão — qual storage usar

| Critério | In-memory | Redis | PostgreSQL | pgvector |
|---|---|---|---|---|
| Dev / prototipação | ✅ ideal | ⚠️ ok | ❌ excessivo | ❌ excessivo |
| Estado de sessão (<1h) | ❌ frágil | ✅ ideal | ⚠️ ok | ❌ irrelevante |
| Estado durável / auditoria | ❌ não persiste | ⚠️ configurar AOF | ✅ ideal | ✅ ideal |
| Busca semântica | ❌ | ❌ | ❌ | ✅ ideal |
| Múltiplos workers | ❌ | ✅ | ✅ | ✅ |
| Custo (infra) | Grátis | Baixo | Médio | Médio |
