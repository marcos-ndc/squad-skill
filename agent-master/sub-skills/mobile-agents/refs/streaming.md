# Streaming de Tokens em Apps Mobile (SSE + Expo)

> Versões de referência:
> - Backend: `fastapi==0.115.6`, `anthropic==0.40.0`, `uvicorn==0.32.0`
> - Mobile: `expo-modules-core` (SDK 52+), `react-native==0.76.x`
> - Verificar versões mais recentes no PyPI e npmjs.com

---

## Arquitetura de streaming

```
Expo App
  ↓  fetch() com ReadableStream
FastAPI /stream endpoint
  ↓  httpx.AsyncClient com stream=True
Anthropic API (stream=True)
```

---

## Backend FastAPI — endpoint de streaming

```python
# pip install fastapi==0.115.6 anthropic==0.40.0 uvicorn==0.32.0
# Verificar versões mais recentes no PyPI

from fastapi import FastAPI, Header, HTTPException
from fastapi.responses import StreamingResponse
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
import anthropic
import asyncio
import json

app = FastAPI()

# CORS necessário para o app mobile
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # em produção, especifique o domínio
    allow_methods=["POST", "OPTIONS"],
    allow_headers=["*"],
)

client = anthropic.AsyncAnthropic()

class ChatRequest(BaseModel):
    mensagem: str
    historico: list[dict] = []  # [{"role": "user", "content": "..."}]
    session_id: str = ""

async def stream_anthropic(mensagem: str, historico: list[dict]):
    """Gera tokens do Anthropic como SSE"""
    mensagens = historico + [{"role": "user", "content": mensagem}]

    async with client.messages.stream(
        model="claude-haiku-4-5-20251001",  # use o modelo mais recente
        max_tokens=1000,
        messages=mensagens
    ) as stream:
        async for text in stream.text_stream:
            # Formato SSE padrão
            yield f"data: {json.dumps({'token': text})}\n\n"

        # Sinaliza o fim do stream
        yield f"data: {json.dumps({'done': True})}\n\n"

@app.post("/chat/stream")
async def chat_stream(
    request: ChatRequest,
    authorization: str = Header(None)
):
    # Validar token JWT (implemente sua lógica de auth aqui)
    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Token inválido")

    return StreamingResponse(
        stream_anthropic(request.mensagem, request.historico),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",  # desativa buffer do Nginx
        }
    )

# Endpoint de health check
@app.get("/health")
async def health():
    return {"status": "ok"}
```

---

## App Expo — consumir o stream

```typescript
// React Native / Expo — sem dependências externas para SSE básico
// Usa fetch() nativo com ReadableStream (disponível no Expo SDK 50+)

import React, { useState, useCallback, useRef } from 'react';
import { View, Text, TextInput, TouchableOpacity, ScrollView, StyleSheet } from 'react-native';

const API_URL = 'https://seu-backend.railway.app'; // ou localhost:8000 em dev

interface Mensagem {
  role: 'user' | 'assistant';
  content: string;
}

export default function ChatAgente() {
  const [mensagens, setMensagens] = useState<Mensagem[]>([]);
  const [input, setInput] = useState('');
  const [carregando, setCarregando] = useState(false);
  const [streamingText, setStreamingText] = useState('');
  const abortControllerRef = useRef<AbortController | null>(null);
  const scrollViewRef = useRef<ScrollView>(null);

  const enviarMensagem = useCallback(async () => {
    if (!input.trim() || carregando) return;

    const novaMensagem: Mensagem = { role: 'user', content: input };
    const historicoAtualizado = [...mensagens, novaMensagem];

    setMensagens(historicoAtualizado);
    setInput('');
    setCarregando(true);
    setStreamingText('');

    // Criar AbortController para permitir cancelamento
    abortControllerRef.current = new AbortController();

    try {
      const token = await obterToken(); // sua função de auth

      const response = await fetch(`${API_URL}/chat/stream`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${token}`,
        },
        body: JSON.stringify({
          mensagem: input,
          historico: mensagens.map(m => ({ role: m.role, content: m.content })),
          session_id: 'usuario-123',
        }),
        signal: abortControllerRef.current.signal,
      });

      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      if (!response.body) throw new Error('Stream não disponível');

      // Processar o stream de tokens
      const reader = response.body.getReader();
      const decoder = new TextDecoder();
      let textoCompleto = '';
      let buffer = '';

      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        buffer += decoder.decode(value, { stream: true });
        const linhas = buffer.split('\n');
        buffer = linhas.pop() || ''; // última linha pode estar incompleta

        for (const linha of linhas) {
          if (!linha.startsWith('data: ')) continue;

          try {
            const dados = JSON.parse(linha.slice(6));

            if (dados.token) {
              textoCompleto += dados.token;
              setStreamingText(textoCompleto); // atualiza a UI a cada token
            }

            if (dados.done) {
              // Stream finalizado — adiciona mensagem ao histórico
              setMensagens(prev => [
                ...prev,
                { role: 'assistant', content: textoCompleto }
              ]);
              setStreamingText('');
            }
          } catch {
            // linha incompleta ou malformada — ignora
          }
        }
      }

    } catch (error: any) {
      if (error.name === 'AbortError') {
        console.log('Stream cancelado pelo usuário');
      } else {
        console.error('Erro no stream:', error);
        // Mostrar erro amigável ao usuário
        setMensagens(prev => [
          ...prev,
          { role: 'assistant', content: '⚠️ Erro ao conectar. Tente novamente.' }
        ]);
      }
    } finally {
      setCarregando(false);
      setStreamingText('');
      abortControllerRef.current = null;
    }
  }, [input, mensagens, carregando]);

  // Cancelar o stream em andamento
  const cancelarStream = () => {
    abortControllerRef.current?.abort();
    setCarregando(false);
    setStreamingText('');
  };

  return (
    <View style={styles.container}>
      <ScrollView
        ref={scrollViewRef}
        style={styles.mensagens}
        onContentSizeChange={() => scrollViewRef.current?.scrollToEnd({ animated: true })}
      >
        {mensagens.map((msg, i) => (
          <View key={i} style={[styles.bolha, msg.role === 'user' ? styles.usuario : styles.agente]}>
            <Text style={styles.texto}>{msg.content}</Text>
          </View>
        ))}

        {/* Mensagem sendo streamada */}
        {streamingText ? (
          <View style={[styles.bolha, styles.agente]}>
            <Text style={styles.texto}>{streamingText}</Text>
            <Text style={styles.cursor}>▋</Text>
          </View>
        ) : null}

        {/* Indicador de carregamento antes do primeiro token */}
        {carregando && !streamingText ? (
          <View style={[styles.bolha, styles.agente]}>
            <Text style={styles.pensando}>Pensando...</Text>
          </View>
        ) : null}
      </ScrollView>

      <View style={styles.inputArea}>
        <TextInput
          style={styles.input}
          value={input}
          onChangeText={setInput}
          placeholder="Digite sua mensagem..."
          multiline
          editable={!carregando}
        />
        {carregando ? (
          <TouchableOpacity style={styles.botaoCancelar} onPress={cancelarStream}>
            <Text style={styles.botaoTexto}>⏹</Text>
          </TouchableOpacity>
        ) : (
          <TouchableOpacity style={styles.botaoEnviar} onPress={enviarMensagem} disabled={!input.trim()}>
            <Text style={styles.botaoTexto}>➤</Text>
          </TouchableOpacity>
        )}
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#f5f5f5' },
  mensagens: { flex: 1, padding: 16 },
  bolha: { maxWidth: '80%', padding: 12, borderRadius: 16, marginBottom: 8 },
  usuario: { backgroundColor: '#007AFF', alignSelf: 'flex-end' },
  agente: { backgroundColor: '#fff', alignSelf: 'flex-start', shadowColor: '#000', shadowOpacity: 0.05, shadowRadius: 4 },
  texto: { fontSize: 16, color: '#1a1a1a' },
  cursor: { color: '#007AFF', fontWeight: 'bold' },
  pensando: { color: '#999', fontStyle: 'italic' },
  inputArea: { flexDirection: 'row', padding: 12, backgroundColor: '#fff', borderTopWidth: 1, borderTopColor: '#eee' },
  input: { flex: 1, minHeight: 44, maxHeight: 120, backgroundColor: '#f0f0f0', borderRadius: 22, paddingHorizontal: 16, paddingVertical: 10, fontSize: 16, marginRight: 8 },
  botaoEnviar: { width: 44, height: 44, backgroundColor: '#007AFF', borderRadius: 22, justifyContent: 'center', alignItems: 'center' },
  botaoCancelar: { width: 44, height: 44, backgroundColor: '#FF3B30', borderRadius: 22, justifyContent: 'center', alignItems: 'center' },
  botaoTexto: { color: '#fff', fontSize: 18 },
});

// Placeholder — implemente com seu sistema de auth
async function obterToken(): Promise<string> {
  return 'seu-jwt-token';
}
```

---

## Tratamento de conectividade instável

```typescript
// Retry automático com backoff exponencial
async function fetchComRetry(
  url: string,
  options: RequestInit,
  maxTentativas = 3
): Promise<Response> {
  for (let tentativa = 0; tentativa < maxTentativas; tentativa++) {
    try {
      const response = await fetch(url, {
        ...options,
        // Timeout de 30s para conexão inicial
        signal: AbortSignal.timeout(30000),
      });
      if (response.ok) return response;
      if (response.status < 500) throw new Error(`HTTP ${response.status}`); // não retenta 4xx
    } catch (error: any) {
      if (tentativa === maxTentativas - 1) throw error;
      if (error.name === 'AbortError') throw error; // não retenta cancelamento manual

      // Backoff exponencial: 1s, 2s, 4s
      const espera = Math.pow(2, tentativa) * 1000;
      console.log(`Tentativa ${tentativa + 1} falhou. Tentando novamente em ${espera}ms...`);
      await new Promise(r => setTimeout(r, espera));
    }
  }
  throw new Error('Máximo de tentativas atingido');
}
```

## Armadilhas de streaming mobile

- **Buffer do Nginx** — adicione `X-Accel-Buffering: no` no header da resposta; sem isso o Nginx acumula o stream
- **Timeout de conexão** — configure timeout explícito; conexões mobile podem cair silenciosamente
- **Cancelamento** — sempre implemente AbortController para o usuário poder parar o stream
- **iOS Background** — streams são interrompidos quando o app vai para background; salve o estado
- **Reconexão** — se o stream cair no meio, decida se reabre ou mostra o que foi recebido
- **Encoding** — use `TextDecoder` com `{ stream: true }` para handles de caracteres multibyte (acentos, emojis)
