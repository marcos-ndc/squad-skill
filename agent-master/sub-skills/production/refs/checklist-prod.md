# Checklist Pré-Deploy — Agente em Produção

> Use este checklist antes de qualquer deploy em produção.
> Cada item é obrigatório. Sem exceções.

---

## 🔧 Código e Configuração

- [ ] Todas as dependências com versões pinadas no `requirements.txt` ou `package.json`
- [ ] Nenhuma API key ou secret hardcoded no código (use variáveis de ambiente)
- [ ] Arquivo `.env` está no `.gitignore` e nunca foi commitado
- [ ] `DEBUG=False` ou equivalente em produção
- [ ] Timeout configurado em todas as chamadas ao LLM (máximo 60s)
- [ ] Versão do modelo de LLM explicitamente declarada (não use "latest" em produção)

---

## 💰 Custo e Tokens

- [ ] Custo estimado por request calculado (tokens input + output × preço do modelo)
- [ ] Custo máximo mensal estimado com base em projeção de uso
- [ ] Alert configurado para custo diário > threshold definido
- [ ] Modelo menor testado para a tarefa (Haiku antes de Sonnet, Sonnet antes de Opus)
- [ ] Prompt compression aplicada se o sistema prompt for > 1.000 tokens
- [ ] Cache de prompts habilitado se houver system prompt longo e repetido

---

## 🔍 Observabilidade

- [ ] Tracing configurado (LangSmith, Langfuse ou Helicone)
- [ ] Cada request logar: user_id, session_id, modelo, tokens, latência, status
- [ ] Logs sem dados pessoais (sem conteúdo de mensagens, sem PII)
- [ ] Dashboard de custo por hora/dia acessível
- [ ] Alert de error rate > 2% nos últimos 15 minutos
- [ ] Alert de latência p95 > SLO (defina o SLO antes do deploy)
- [ ] Health check endpoint funcionando (`/health` retorna 200)

---

## 🔒 Segurança

- [ ] Inputs do usuário delimitados com tags explícitas (ex: `<user_input>`)
- [ ] Sanitização de inputs implementada
- [ ] Rate limiting por usuário (por minuto e por hora)
- [ ] Autenticação configurada em todos os endpoints (JWT ou API key)
- [ ] HTTPS habilitado (Traefik, Railway e Azure configuram automaticamente)
- [ ] Circuit breaker implementado para falhas do provider de LLM
- [ ] Output do LLM validado antes de usar (Pydantic, JSON Schema ou Guardrails)
- [ ] PII masking aplicado se o domínio lida com dados sensíveis

---

## 🏗️ Infraestrutura

- [ ] Docker image buildada e testada localmente antes do deploy
- [ ] Variáveis de ambiente configuradas na plataforma de deploy
- [ ] Banco de dados com backup automático configurado
- [ ] Redis com persistência habilitada (appendonly yes) se usado para estado
- [ ] Recursos de CPU e memória dimensionados (mínimo: 0.5 CPU, 512MB RAM para agente simples)
- [ ] Política de restart configurada (restart: unless-stopped ou equivalente)
- [ ] Logs centralizados e acessíveis

---

## 🔁 Fallback e Resiliência

- [ ] Fallback implementado para quando o provider de LLM falhar (resposta padrão, modelo menor, cache)
- [ ] Retentativas com backoff exponencial para erros transientes
- [ ] Mensagem de erro amigável ao usuário em caso de falha
- [ ] Comportamento testado com provider offline (simule falha da API)
- [ ] Comportamento testado com timeout (simule resposta lenta)

---

## 🧪 Testes

- [ ] Testes de integração rodando contra o ambiente de staging
- [ ] Teste de carga básico executado (simule pico de uso esperado)
- [ ] Casos de edge testados: input vazio, input muito longo, input com caracteres especiais
- [ ] Comportamento de prompt injection testado e bloqueado
- [ ] Rollback testado (sabe como reverter para a versão anterior rapidamente)

---

## 📋 Operacional

- [ ] Runbook de operação documentado (como fazer deploy, rollback, restart)
- [ ] Contato de escalação definido (quem acionar se o agente falhar em produção)
- [ ] SLO definido e documentado (ex: p95 < 5s, error rate < 1%, uptime > 99.5%)
- [ ] Processo de atualização do modelo documentado (como trocar modelo sem downtime)

---

## ✅ Aprovação final

```
[ ] Todos os itens acima foram verificados
[ ] Teste de fumaça executado no ambiente de staging
[ ] Aprovação do responsável técnico obtida
[ ] Horário de deploy definido (evite horários de pico)
[ ] Monitoramento ativo nas primeiras 2 horas após o deploy
```

---

**Deploy bloqueado** se qualquer item das seções **Custo**, **Observabilidade**, **Segurança** ou **Fallback** estiver sem check.
