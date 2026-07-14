---
protocol: feature-flow
description: Fluxo completo para desenvolvimento de uma nova feature com o squad
---

# Protocol: Feature Flow

Usado pelo Orquestrador para coordenar o desenvolvimento de uma nova feature.
Adapte removendo agentes não aplicáveis ao contexto.

---

## Execução Sequencial

```
FASE 0 — CLASSIFY (Orquestrador)
  ├── Identifica stack
  ├── Lista agentes necessários
  └── Detecta complexidade (LOW/MEDIUM/HIGH)

FASE 1 — CONTRACTS (Backend ou Frontend/Mobile owner)
  ├── Define API contracts (OpenAPI) ou component contracts
  ├── Define eventos publicados (Domain Events)
  └── Compartilha contratos com outros agentes ← gate

FASE 2 — SECURITY REVIEW DOS CONTRATOS (Security)
  ├── Threat model rápido (STRIDE)
  ├── Identifica riscos nos contratos definidos
  └── Aprova ou solicita ajustes ← gate

FASE 3 — TEST STRATEGY (QA)
  ├── Mapeia FR → casos de teste
  ├── Define pirâmide de testes para a feature
  └── Gera test plan com edge cases

FASE 4 — IMPLEMENTATION BRIEF (todos os agentes owners)
  ├── Backend: implementação por camada
  ├── Frontend/Mobile: componentes e estado
  └── Data/AI: se aplicável

FASE 5 — INFRA REQUIREMENTS (DevOps)
  ├── Variáveis de ambiente necessárias
  ├── Recursos de infra (filas, cache, storage)
  └── Pipeline de deploy para a feature

FASE 6 — INTEGRATION (Orquestrador)
  ├── Consolida saídas de todos os agentes
  ├── Identifica conflitos e resolve
  └── Produz Squad Output Document
```

---

## Squad Output Document Template

```markdown
# Feature: [Nome] — Squad Output

## Sumário executivo
[1 parágrafo: o que a feature faz, quem usa, qual problema resolve]

## Decisões de arquitetura
[ADRs dos agentes, trade-offs importantes]

## Contratos definidos
### API
[endpoints, request/response schemas]

### Eventos publicados
[Domain Events com payload]

### Interfaces entre serviços
[protocolos de comunicação]

## Riscos e mitigações
[saída do Security Agent — P0/P1/P2]

## Estratégia de testes
[saída do QA Agent — pirâmide, cobertura, edge cases]

## Requisitos de infra
[saída do DevOps Agent — env vars, recursos, pipeline]

## Plano de implementação
[tasks ordenadas, quem faz o quê, dependências]

## Definition of Done
- [ ] Todos os testes passando (unit, integration, E2E)
- [ ] Coverage ≥ thresholds definidos
- [ ] Zero findings P0 de segurança
- [ ] Deploy em staging validado
- [ ] Smoke tests passando em staging
- [ ] Documentação atualizada
```

---

## Matriz de handoff entre agentes

```
Backend define   → Frontend/Mobile consome (OpenAPI spec)
Security revisa  → Backend/Frontend/Mobile corrige
QA define        → todos escrevem testes conforme o plano
DevOps configura → todos usam as variáveis e pipeline

Conflito de contratos  → Backend é o owner da decisão
Conflito de segurança  → Security tem veto (P0 bloqueia)
Conflito de infra      → DevOps decide com input de Backend
```
