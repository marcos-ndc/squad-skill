# Integração Expo ↔ FastAPI — Backend de Agente

> Versões de referência:
> - Backend: `fastapi==0.115.6`, `python-jose==3.3.0`, `passlib==1.7.4`, `anthropic==0.40.0`
> - Mobile: Expo SDK 52+, `expo-secure-store==14.0.0`
> - Verificar versões mais recentes no PyPI e npmjs.com

---

## Arquitetura completa

```
┌─────────────────────────────────────┐
│           Expo App                  │
│  ┌───────────┐  ┌────────────────┐  │
│  │  Chat UI  │  │  Auth (JWT)    │  │
│  └─────┬─────┘  └───────┬────────┘  │
└────────┼────────────────┼───────────┘
         │ HTTPS + SSE    │ HTTPS
         ▼                ▼
┌─────────────────────────────────────┐
│         FastAPI Backend             │
│  ┌──────────┐  ┌──────────────────┐ │
│  │ /chat    │  │ /auth/token      │ │
│  │ /stream  │  │ JWT middleware   │ │
│  └────┬─────┘  └──────────────────┘ │
│       │                             │
│  ┌────▼──────────────────────────┐  │
│  │       Agente (LangGraph)      │  │
│  │  tools / memória / estado     │  │
│  └────────────────┬──────────────┘  │
└───────────────────┼─────────────────┘
                    │
         ┌──────────┴──────────┐
         ▼                     ▼
   Anthropic API          PostgreSQL
   (Claude)               (estado/memória)
```

---

## Backend FastAPI completo com JWT

```python
# pip install fastapi==0.115.6 python-jose==3.3.0 passlib==1.7.4
# pip install anthropic==0.40.0 uvicorn==0.32.0
# Verificar versões mais recentes no PyPI

from fastapi import FastAPI, Depends, HTTPException, Header
from fastapi.responses import StreamingResponse
from fastapi.middleware.cors import CORSMiddleware
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jose import JWTError, jwt
from passlib.context import CryptContext
from pydantic import BaseModel
from datetime import datetime, timedelta
import anthropic
import json
import os

app = FastAPI(title="Agente API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # especifique domínios em produção
    allow_methods=["*"],
    allow_headers=["*"],
)

# Configuração JWT
SECRET_KEY = os.environ["JWT_SECRET_KEY"]  # nunca hardcode — use variável de ambiente
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60 * 24  # 24 horas

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="auth/token")

# --- Auth ---

def criar_token(data: dict) -> str:
    payload = data.copy()
    payload["exp"] = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

async def get_usuario_atual(token: str = Depends(oauth2_scheme)) -> dict:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id = payload.get("sub")
        if not user_id:
            raise HTTPException(status_code=401, detail="Token inválido")
        return {"user_id": user_id}
    except JWTError:
        raise HTTPException(status_code=401, detail="Token expirado ou inválido")

@app.post("/auth/token")
async def login(form: OAuth2PasswordRequestForm = Depends()):
    # Implemente sua validação de usuário aqui
    # Exemplo simplificado:
    if form.username == "demo" and form.password == "demo123":
        token = criar_token({"sub": form.username})
        return {"access_token": token, "token_type": "bearer"}
    raise HTTPException(status_code=401, detail="Credenciais inválidas")

# --- Agente ---

client = anthropic.AsyncAnthropic()

class ChatRequest(BaseModel):
    mensagem: str
    historico: list[dict] = []
    session_id: str = ""

async def executar_agente_stream(mensagem: str, historico: list[dict], user_id: str):
    """Executa o agente e faz streaming dos tokens"""
    # System prompt do agente
    system = f"""Você é um assistente prestativo.
    Usuário: {user_id}
    Data: {datetime.now().strftime('%d/%m/%Y %H:%M')}"""

    mensagens = historico + [{"role": "user", "content": mensagem}]

    async with client.messages.stream(
        model="claude-haiku-4-5-20251001",  # use o modelo mais recente
        max_tokens=1000,
        system=system,
        messages=mensagens
    ) as stream:
        # Sinaliza início de tool use (se houver)
        async for event in stream:
            if hasattr(event, 'type'):
                if event.type == 'content_block_start':
                    if hasattr(event.content_block, 'type') and event.content_block.type == 'tool_use':
                        tool_name = event.content_block.name
                        yield f"data: {json.dumps({'type': 'tool_start', 'tool': tool_name, 'desc': f'Executando {tool_name}...'})}\n\n"

        # Stream dos tokens de texto
        async for text in stream.text_stream:
            yield f"data: {json.dumps({'token': text})}\n\n"

        yield f"data: {json.dumps({'done': True})}\n\n"

@app.post("/chat/stream")
async def chat_stream(
    request: ChatRequest,
    usuario: dict = Depends(get_usuario_atual)
):
    return StreamingResponse(
        executar_agente_stream(request.mensagem, request.historico, usuario["user_id"]),
        media_type="text/event-stream",
        headers={"X-Accel-Buffering": "no", "Cache-Control": "no-cache"}
    )

@app.get("/health")
async def health():
    return {"status": "ok", "timestamp": datetime.utcnow().isoformat()}
```

---

## App Expo — configuração de ambiente e auth

```typescript
// app.config.js — variáveis de ambiente no Expo
export default {
  expo: {
    name: 'MeuApp',
    slug: 'meu-app',
    extra: {
      // Acesse com: Constants.expoConfig.extra.apiUrl
      apiUrl: process.env.API_URL || 'http://localhost:8000',
    },
  },
};
```

```typescript
// services/auth.ts — gerenciar token JWT com SecurStore
import * as SecureStore from 'expo-secure-store';
// npx expo install expo-secure-store

const CHAVE_TOKEN = 'jwt_token';

export async function salvarToken(token: string): Promise<void> {
  await SecureStore.setItemAsync(CHAVE_TOKEN, token);
}

export async function obterToken(): Promise<string | null> {
  return await SecureStore.getItemAsync(CHAVE_TOKEN);
}

export async function removerToken(): Promise<void> {
  await SecureStore.deleteItemAsync(CHAVE_TOKEN);
}

export async function login(username: string, password: string): Promise<boolean> {
  const apiUrl = 'https://seu-backend.railway.app'; // use Constants.expoConfig.extra.apiUrl
  const form = new FormData();
  form.append('username', username);
  form.append('password', password);

  try {
    const response = await fetch(`${apiUrl}/auth/token`, {
      method: 'POST',
      body: form,
    });

    if (!response.ok) return false;
    const { access_token } = await response.json();
    await salvarToken(access_token);
    return true;
  } catch {
    return false;
  }
}

export async function logout(): Promise<void> {
  await removerToken();
}
```

---

## Deploy local para desenvolvimento

```bash
# Backend FastAPI
cd backend/
pip install -r requirements.txt
JWT_SECRET_KEY=dev-secret-key-nao-usar-em-producao uvicorn main:app --reload --port 8000

# Para Expo acessar o backend local no dispositivo físico:
# Use o IP da sua máquina na rede local (não localhost)
# Exemplo: http://192.168.1.100:8000

# Para descobrir seu IP:
# macOS/Linux: ifconfig | grep "inet "
# Windows: ipconfig
```

## Checklist de integração Expo ↔ FastAPI

- [ ] JWT secret em variável de ambiente (nunca no código)
- [ ] Token armazenado no SecureStore (não AsyncStorage)
- [ ] CORS configurado corretamente no FastAPI
- [ ] `X-Accel-Buffering: no` no header de streaming
- [ ] Variáveis de ambiente via `app.config.js` e `Constants.expoConfig.extra`
- [ ] Tratamento de token expirado (logout automático ou refresh token)
- [ ] Timeout configurado no fetch (evita conexões penduradas)
- [ ] Health check endpoint para monitorar o backend
