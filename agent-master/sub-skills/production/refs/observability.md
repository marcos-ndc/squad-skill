# Observabilidade de Agentes em Produção

> Regra de ouro: **nenhum agente vai a produção sem observabilidade de custo e qualidade.**

---

## As 3 ferramentas principais

```
LangSmith  → trace completo de cada step do agente, replay de erros, dashboard
Langfuse   → open-source, self-hostable, custo por request, ideal para controle total
Helicone   → proxy de LLM com métricas automáticas, zero código adicional
```

---

## LangSmith — trace passo a passo

```python
# pip install langsmith==0.2.3 langchain-anthropic==0.2.4
# Verificar versões mais recentes no PyPI

import os
os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = "sua-chave-langsmith"
os.environ["LANGCHAIN_PROJECT"] = "meu-agente-producao"

# Com LangGraph — funciona automaticamente após setar as variáveis acima
from langgraph.graph import StateGraph
# ... construa seu grafo normalmente ...
# Todos os runs são trackeados automaticamente no LangSmith

# Para adicionar metadata customizada ao trace:
from langchain_core.tracers.context import tracing_v2_enabled

with tracing_v2_enabled(project_name="meu-agente", tags=["producao", "v2"]):
    resultado = agente.invoke(estado, config={"metadata": {"user_id": "123", "session": "abc"}})
```

```python
# Rastrear funções arbitrárias (não só LangChain)
from langsmith import traceable

@traceable(name="minha_funcao_customizada", run_type="tool")
async def buscar_dados_externos(query: str) -> dict:
    # Esta função aparece no trace do LangSmith
    resultado = await api_externa.buscar(query)
    return resultado
```

**O que o LangSmith mostra:**
- Cada chamada ao LLM com prompt, tokens e custo
- Árvore de execução do agente (qual node chamou o quê)
- Replay de qualquer run para debug
- Métricas agregadas: latência p50/p95/p99, taxa de erro, custo por hora/dia

---

## Langfuse — open-source e self-hostable

```bash
# Deploy Langfuse com Docker (self-hosted)
git clone https://github.com/langfuse/langfuse.git
cd langfuse
docker compose up -d

# Acesse: http://localhost:3000
# Crie um projeto e copie a Public Key e Secret Key
```

```python
# pip install langfuse==2.53.1
# Verificar versão mais recente no PyPI

from langfuse import Langfuse
from langfuse.decorators import observe, langfuse_context
import time

langfuse = Langfuse(
    public_key="pk-lf-...",
    secret_key="sk-lf-...",
    host="http://localhost:3000"  # ou seu domínio self-hosted
)

# Rastrear uma sessão completa do agente
@observe(name="agente_chat")
async def executar_agente(mensagem: str, user_id: str) -> str:
    # Adicionar metadata ao trace
    langfuse_context.update_current_trace(
        user_id=user_id,
        session_id=f"session-{user_id}",
        tags=["producao"]
    )

    inicio = time.time()
    resposta = await chamar_llm(mensagem)
    duracao = time.time() - inicio

    # Registrar geração com custo
    langfuse_context.update_current_observation(
        usage={
            "input": 150,        # tokens de input (obtenha do response)
            "output": 80,        # tokens de output
            "total_cost": 0.002  # custo em USD
        },
        metadata={"duracao_ms": duracao * 1000}
    )

    return resposta

# Registrar feedback do usuário
def registrar_feedback(trace_id: str, nota: int):
    langfuse.score(
        trace_id=trace_id,
        name="feedback_usuario",
        value=nota,  # 1 (positivo) ou -1 (negativo)
        comment="Feedback direto do usuário"
    )
```

---

## Helicone — proxy com métricas zero-código

```python
# pip install anthropic==0.40.0
# Verificar versão mais recente no PyPI
# Helicone funciona como proxy — sem SDK adicional

import anthropic

# Substituir a base_url e adicionar o header da API key do Helicone
client = anthropic.Anthropic(
    api_key="sua-anthropic-key",
    base_url="https://anthropic.helicone.ai",
    default_headers={
        "Helicone-Auth": f"Bearer {sua_helicone_api_key}",
        # Metadata opcional para filtragem no dashboard
        "Helicone-User-Id": user_id,
        "Helicone-Session-Id": session_id,
        "Helicone-Property-Ambiente": "producao",
    }
)

# Use normalmente — o proxy captura tudo automaticamente
response = client.messages.create(
    model="claude-haiku-4-5-20251001",
    max_tokens=1000,
    messages=[{"role": "user", "content": "Olá"}]
)
```

**O que o Helicone monitora automaticamente:**
- Custo por request, por usuário, por dia
- Latência (TTFT e total)
- Taxa de erro por modelo
- Cache de prompts (reduz custo de requests repetidos)
- Rate limiting por usuário

---

## Configuração de alertas

```python
# Exemplo com alertas via Slack (fire-and-forget)
import httpx
import asyncio
from datetime import datetime

SLACK_WEBHOOK = os.environ.get("SLACK_WEBHOOK_URL")

# Thresholds de alerta
ALERTA_CUSTO_DIARIO_USD = 50.0
ALERTA_ERROR_RATE = 0.02    # 2%
ALERTA_LATENCIA_P95_MS = 5000  # 5 segundos

async def enviar_alerta_slack(titulo: str, mensagem: str, urgente: bool = False):
    if not SLACK_WEBHOOK:
        return
    emoji = "🚨" if urgente else "⚠️"
    payload = {
        "text": f"{emoji} *{titulo}*",
        "blocks": [{
            "type": "section",
            "text": {"type": "mrkdwn", "text": f"{emoji} *{titulo}*\n{mensagem}\n_{datetime.now().strftime('%d/%m/%Y %H:%M')}_"}
        }]
    }
    async with httpx.AsyncClient() as client:
        await client.post(SLACK_WEBHOOK, json=payload, timeout=5)

# Middleware FastAPI para monitorar métricas
from fastapi import Request
import time

@app.middleware("http")
async def monitorar_requests(request: Request, call_next):
    inicio = time.time()
    response = await call_next(request)
    duracao_ms = (time.time() - inicio) * 1000

    # Alerta de latência alta
    if duracao_ms > ALERTA_LATENCIA_P95_MS and request.url.path.startswith("/chat"):
        asyncio.create_task(enviar_alerta_slack(
            "Latência Alta",
            f"Endpoint `{request.url.path}` levou {duracao_ms:.0f}ms",
            urgente=False
        ))

    # Alerta de erro
    if response.status_code >= 500:
        asyncio.create_task(enviar_alerta_slack(
            "Erro 5xx",
            f"Endpoint `{request.url.path}` retornou {response.status_code}",
            urgente=True
        ))

    return response
```

---

## Métricas mínimas para qualquer agente em produção

```
Por request — rastrear:
  ✅ modelo usado + versão do prompt
  ✅ tokens input / output / custo estimado em USD
  ✅ latência TTFT (time to first token) e total
  ✅ user_id e session_id
  ✅ se houve erro ou fallback

Alertas — disparar quando:
  🚨 custo diário > threshold definido
  🚨 error rate > 2% nos últimos 15 minutos
  ⚠️ latência p95 > SLO definido
  ⚠️ score de qualidade caindo (drift detectado)
  ⚠️ rate limit do provider atingido
```
