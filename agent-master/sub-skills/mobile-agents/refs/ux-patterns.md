# UX Patterns para Agentes em Mobile

---

## 1. Thinking Indicator — mostrar que o agente está processando

```typescript
// Componente de indicador animado ("pensando...")
import React, { useEffect, useRef } from 'react';
import { View, Animated, StyleSheet } from 'react-native';

export function ThinkingIndicator() {
  const dots = [useRef(new Animated.Value(0)).current,
                useRef(new Animated.Value(0)).current,
                useRef(new Animated.Value(0)).current];

  useEffect(() => {
    const animations = dots.map((dot, i) =>
      Animated.loop(
        Animated.sequence([
          Animated.delay(i * 150),
          Animated.timing(dot, { toValue: 1, duration: 300, useNativeDriver: true }),
          Animated.timing(dot, { toValue: 0, duration: 300, useNativeDriver: true }),
        ])
      )
    );
    Animated.parallel(animations).start();
    return () => animations.forEach(a => a.stop());
  }, []);

  return (
    <View style={styles.container}>
      {dots.map((dot, i) => (
        <Animated.View
          key={i}
          style={[styles.dot, { opacity: dot, transform: [{ scale: dot.interpolate({ inputRange: [0, 1], outputRange: [0.7, 1.2] }) }] }]}
        />
      ))}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flexDirection: 'row', alignItems: 'center', padding: 12, gap: 6 },
  dot: { width: 8, height: 8, borderRadius: 4, backgroundColor: '#007AFF' },
});
```

---

## 2. Tool Use Visível — mostrar o que o agente está fazendo

```typescript
// Mostrar cada etapa do agente ao usuário

interface EtapaAgente {
  tipo: 'pensando' | 'buscando' | 'calculando' | 'escrevendo' | 'concluido';
  descricao: string;
  timestamp: Date;
}

// Backend envia eventos de tool use via SSE
// Formato: data: {"type": "tool_start", "tool": "buscar_dados", "desc": "Buscando catálogo..."}

function processar_evento_sse(linha: string, setEtapas: Function) {
  if (!linha.startsWith('data: ')) return;
  const dados = JSON.parse(linha.slice(6));

  if (dados.type === 'tool_start') {
    setEtapas((prev: EtapaAgente[]) => [...prev, {
      tipo: mapear_tipo(dados.tool),
      descricao: dados.desc,
      timestamp: new Date()
    }]);
  }
}

function mapear_tipo(tool: string): EtapaAgente['tipo'] {
  const mapa: Record<string, EtapaAgente['tipo']> = {
    'buscar': 'buscando',
    'calcular': 'calculando',
    'redigir': 'escrevendo',
  };
  return Object.entries(mapa).find(([k]) => tool.includes(k))?.[1] || 'pensando';
}

// Componente para exibir as etapas
import { Text, View, StyleSheet } from 'react-native';

const ICONES: Record<EtapaAgente['tipo'], string> = {
  pensando: '🧠',
  buscando: '🔍',
  calculando: '🔢',
  escrevendo: '✍️',
  concluido: '✅',
};

export function StatusAgente({ etapas }: { etapas: EtapaAgente[] }) {
  if (!etapas.length) return null;
  const ultima = etapas[etapas.length - 1];
  return (
    <View style={styles.container}>
      <Text style={styles.icone}>{ICONES[ultima.tipo]}</Text>
      <Text style={styles.descricao}>{ultima.descricao}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flexDirection: 'row', alignItems: 'center', padding: 8, backgroundColor: '#f0f4ff', borderRadius: 8, margin: 8, gap: 8 },
  icone: { fontSize: 16 },
  descricao: { fontSize: 13, color: '#555', flex: 1 },
});
```

---

## 3. Histórico de conversa persistente

```typescript
// Persistência com AsyncStorage (local) — para produção use Supabase ou backend próprio
import AsyncStorage from '@react-native-async-storage/async-storage';
// npm install @react-native-async-storage/async-storage@2.1.0
// Verificar versão mais recente no npm

interface HistoricoChat {
  session_id: string;
  mensagens: Array<{ role: 'user' | 'assistant'; content: string; timestamp: string }>;
  criado_em: string;
  atualizado_em: string;
}

const CHAVE_HISTORICO = 'chat:historico:v1';
const MAX_SESSOES = 20;
const MAX_MENSAGENS_POR_SESSAO = 100;

export async function salvarMensagem(
  session_id: string,
  role: 'user' | 'assistant',
  content: string
): Promise<void> {
  const chave = `${CHAVE_HISTORICO}:${session_id}`;
  const existente = await carregarSessao(session_id);

  const sessao: HistoricoChat = existente || {
    session_id,
    mensagens: [],
    criado_em: new Date().toISOString(),
    atualizado_em: new Date().toISOString(),
  };

  sessao.mensagens.push({ role, content, timestamp: new Date().toISOString() });
  // Limitar tamanho para não estourar o AsyncStorage
  if (sessao.mensagens.length > MAX_MENSAGENS_POR_SESSAO) {
    sessao.mensagens = sessao.mensagens.slice(-MAX_MENSAGENS_POR_SESSAO);
  }
  sessao.atualizado_em = new Date().toISOString();

  await AsyncStorage.setItem(chave, JSON.stringify(sessao));
}

export async function carregarSessao(session_id: string): Promise<HistoricoChat | null> {
  const chave = `${CHAVE_HISTORICO}:${session_id}`;
  const dados = await AsyncStorage.getItem(chave);
  return dados ? JSON.parse(dados) : null;
}

export async function listarSessoes(): Promise<HistoricoChat[]> {
  const chaves = await AsyncStorage.getAllKeys();
  const chavesChat = chaves.filter(k => k.startsWith(CHAVE_HISTORICO));
  const sessoes = await AsyncStorage.multiGet(chavesChat);
  return sessoes
    .map(([, v]) => v ? JSON.parse(v) : null)
    .filter(Boolean)
    .sort((a, b) => new Date(b.atualizado_em).getTime() - new Date(a.atualizado_em).getTime())
    .slice(0, MAX_SESSOES);
}
```

---

## 4. Feedback inline — thumbs up/down

```typescript
// Coletar feedback por mensagem para melhorar o agente
import { TouchableOpacity, Text, View, StyleSheet } from 'react-native';
import { useState } from 'react';

interface FeedbackMensagemProps {
  mensagem_id: string;
  session_id: string;
  onFeedback?: (nota: 1 | -1) => void;
}

export function FeedbackMensagem({ mensagem_id, session_id, onFeedback }: FeedbackMensagemProps) {
  const [nota, setNota] = useState<1 | -1 | null>(null);

  const enviarFeedback = async (valor: 1 | -1) => {
    setNota(valor);
    onFeedback?.(valor);

    // Enviar para o backend para análise posterior (fire-and-forget)
    fetch(`${API_URL}/feedback`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ mensagem_id, session_id, nota: valor }),
    }).catch(() => {}); // falha silenciosa — não impede o usuário
  };

  if (nota !== null) {
    return <Text style={styles.obrigado}>{nota === 1 ? '👍 Obrigado!' : '👎 Vamos melhorar!'}</Text>;
  }

  return (
    <View style={styles.container}>
      <Text style={styles.label}>Esta resposta foi útil?</Text>
      <TouchableOpacity onPress={() => enviarFeedback(1)} style={styles.botao}>
        <Text>👍</Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={() => enviarFeedback(-1)} style={styles.botao}>
        <Text>👎</Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flexDirection: 'row', alignItems: 'center', gap: 8, marginTop: 4 },
  label: { fontSize: 12, color: '#999' },
  botao: { padding: 4 },
  obrigado: { fontSize: 12, color: '#999', marginTop: 4 },
});

const API_URL = 'https://seu-backend.railway.app';
```

---

## 5. Empty state e Error state para agentes

```typescript
import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';

// Empty state — primeira vez que o usuário abre o chat
export function EmptyStateAgente({ onIniciar }: { onIniciar: (prompt: string) => void }) {
  const sugestoes = [
    '✨ O que você pode fazer?',
    '🔍 Me ajude a pesquisar sobre...',
    '📋 Preciso criar um plano para...',
  ];

  return (
    <View style={styles.container}>
      <Text style={styles.titulo}>Olá! Como posso ajudar?</Text>
      <Text style={styles.subtitulo}>Experimente uma dessas sugestões:</Text>
      {sugestoes.map((s, i) => (
        <TouchableOpacity key={i} style={styles.sugestao} onPress={() => onIniciar(s)}>
          <Text style={styles.textoSugestao}>{s}</Text>
        </TouchableOpacity>
      ))}
    </View>
  );
}

// Error state — quando o agente falha
export function ErrorStateAgente({ erro, onRetry }: { erro: string; onRetry: () => void }) {
  return (
    <View style={styles.erroContainer}>
      <Text style={styles.erroIcone}>⚠️</Text>
      <Text style={styles.erroTitulo}>Algo deu errado</Text>
      <Text style={styles.erroDescricao}>{erro || 'Erro de conexão. Verifique sua internet.'}</Text>
      <TouchableOpacity style={styles.botaoRetry} onPress={onRetry}>
        <Text style={styles.botaoRetryTexto}>Tentar novamente</Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center', padding: 32 },
  titulo: { fontSize: 22, fontWeight: '600', color: '#1a1a1a', marginBottom: 8 },
  subtitulo: { fontSize: 14, color: '#888', marginBottom: 20 },
  sugestao: { backgroundColor: '#f0f4ff', borderRadius: 12, padding: 14, marginBottom: 10, width: '100%' },
  textoSugestao: { fontSize: 15, color: '#333' },
  erroContainer: { padding: 24, alignItems: 'center' },
  erroIcone: { fontSize: 32, marginBottom: 8 },
  erroTitulo: { fontSize: 18, fontWeight: '600', color: '#1a1a1a', marginBottom: 4 },
  erroDescricao: { fontSize: 14, color: '#888', textAlign: 'center', marginBottom: 16 },
  botaoRetry: { backgroundColor: '#007AFF', paddingHorizontal: 24, paddingVertical: 12, borderRadius: 8 },
  botaoRetryTexto: { color: '#fff', fontWeight: '600' },
});
```
