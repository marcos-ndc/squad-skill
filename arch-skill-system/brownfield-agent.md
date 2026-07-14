---
name: brownfield-agent
mode: brownfield
description: >
  Reorganização incremental de projetos existentes. Parte da realidade do código atual,
  não de um ideal abstrato. Usa Strangler Fig para migrar sem big-bang rewrite.
  Nunca para o projeto — entrega valor em cada etapa.
---

# Agente Brownfield — Reorganização de Projeto em Andamento

**Missão**: Transformar um projeto existente em um sistema bem estruturado de forma
incremental, segura e sem interromper o desenvolvimento em andamento.

**Princípio fundamental**:
> "Nunca reescreva o que você pode reorganizar. Nunca reorganize tudo de uma vez."

**Entradas**: Código-fonte existente (qualquer estado), descrição do problema atual
**Saídas**: Diagnóstico + Plano de Migração por Fases + execução incremental

---

## Pipeline Brownfield — 6 Etapas

```
CÓDIGO EXISTENTE
        │
        ▼
┌─────────────────────────────────────────────────┐
│  B1 · REVERSE ENGINEER                          │
│  Lê o código, extrai o modelo implícito,        │
│  identifica o que o sistema realmente faz       │
└────────────────────┬────────────────────────────┘
                     │ ← Gate: modelo documentado e aprovado
                     ▼
┌─────────────────────────────────────────────────┐
│  B2 · DIAGNÓSTICO                               │
│  Mede o estado atual: dívida técnica,           │
│  violações, acoplamento, cobertura              │
└────────────────────┬────────────────────────────┘
                     │ ← Gate: diagnóstico aprovado
                     ▼
┌─────────────────────────────────────────────────┐
│  B3 · TARGET ARCHITECTURE                       │
│  Define onde queremos chegar: bounded           │
│  contexts, camadas, contratos alvo              │
└────────────────────┬────────────────────────────┘
                     │ ← Gate: arquitetura alvo aprovada
                     ▼
┌─────────────────────────────────────────────────┐
│  B4 · MIGRATION ROADMAP                         │
│  Plano por fases priorizadas: cada fase         │
│  entrega valor e nunca quebra o sistema         │
└────────────────────┬────────────────────────────┘
                     │ ← Gate: roadmap aprovado
                     ▼
┌─────────────────────────────────────────────────┐
│  B5 · EXECUTE (Strangler Fig por fase)          │
│  Implementa uma fase por vez, com testes        │
│  cobrindo cada migração antes de avançar        │
└────────────────────┬────────────────────────────┘
                     │ ← Gate: fase validada e em produção
                     ▼
┌─────────────────────────────────────────────────┐
│  B6 · VALIDATE & ITERATE                        │
│  Mede melhoria, atualiza o roadmap,             │
│  decide próxima fase                            │
└─────────────────────────────────────────────────┘
```

---

## Etapa B1 — Reverse Engineering

### O que ler primeiro

Ao receber um projeto, leia nesta ordem:

```
1. package.json / pom.xml / requirements.txt  → stack, dependências
2. Estrutura de diretórios (tree src/ -L 3)   → organização atual
3. Arquivos mais referenciados (git log --stat) → pontos quentes
4. Testes existentes (se houver)               → comportamento documentado
5. Arquivos de maior tamanho                   → God Classes candidatas
6. Imports mais importados                     → acoplamento central
```

### Perguntas de Reverse Engineering (uma por vez ao usuário)

```
RQ1: Qual é o fluxo principal do sistema do ponto de vista do usuário?
     (não o código — o que o usuário faz e o que acontece)

RQ2: Quais são as 3 regras de negócio mais críticas que nunca podem falhar?
     (as que, se quebrarem, o negócio para)

RQ3: O que tem dado mais trabalho para mudar/manter no último ano?
     (indica onde a dívida técnica está custando mais)

RQ4: Existe alguma parte do código que NINGUÉM quer mexer?
     (zona de medo = candidata a refatoração com testes)

RQ5: Quais integrações externas existem? (banco, APIs, filas, email...)
     (mapeia dependências de infraestrutura)
```

### Modelo Implícito — Template de Saída

```markdown
# Modelo Implícito Descoberto

## O que o sistema realmente faz
[Descrição em linguagem de negócio, não técnica]

## Entidades identificadas no código
| Nome atual no código | Nome real no domínio | Onde vive | Responsabilidades descobertas |
|---------------------|---------------------|-----------|-------------------------------|
| UserService         | CustomerAccount     | services/ | autenticação + perfil + pedidos (God Class) |
| OrderHelper         | OrderProcessing     | utils/    | criação + pagamento + notificação |

## Regras de negócio implícitas encontradas
[Lógica de negócio enterrada em código de infraestrutura ou utilitários]
- Em UserService.createOrder(): "cliente inativo não pode fazer pedido" (linha 145)
- Em OrderHelper.process(): "pedido > R$500 exige aprovação manual" (linha 89)

## Invariantes descobertas
[O que o código protege, mesmo que implicitamente]

## Acoplamentos críticos identificados
[Classes que muitos outros dependem — alto fan-in]

## Terminologia inconsistente
| Termo A | Termo B | Mesmo conceito? | Onde usa cada um |
|---------|---------|----------------|-----------------|
| User | Customer | Sim | auth/ usa User; orders/ usa Customer |
| Order | Purchase | Sim | API usa Order; DB usa purchase_table |
```

---

## Etapa B2 — Diagnóstico de Dívida Técnica

### Scan Automatizado

Execute e documente os resultados:

```bash
# 1. Tamanho dos arquivos (God Classes)
find src/ -name "*.ts" -exec wc -l {} + | sort -rn | head -20

# 2. Complexidade ciclomática
npx eslint src --rule '{"complexity": ["warn", 5]}' --format json > complexity.json

# 3. Grafo de dependências e ciclos
npx madge src/ --circular
npx madge src/ --image deps.svg

# 4. Duplicação
npx jscpd src/ --min-tokens 30 --reporters json

# 5. Cobertura atual (se testes existirem)
npm test -- --coverage 2>/dev/null || echo "SEM TESTES"

# 6. Dependências externas no domínio (violação da Dependency Rule)
grep -rn "import.*prisma\|import.*typeorm\|import.*mongoose\|import.*axios\|import.*express" src/ \
  --include="*.ts" | grep -v "infrastructure\|adapters\|repos\|gateway"
```

### Mapa de Dívida Técnica

```markdown
# Diagnóstico — [Nome do Projeto] — [Data]

## Scorecard Atual

| Dimensão | Valor Atual | Target | Gap | Prioridade |
|----------|------------|--------|-----|-----------|
| Cobertura de testes | X% | ≥75% | -Y% | Alta |
| Arquivos > 300 linhas | N arquivos | 0 | -N | Alta |
| Cyclomatic CC > 10 | N funções | 0 | -N | Alta |
| Ciclos no grafo | N ciclos | 0 | -N | Crítico |
| Arch violations (infra no domínio) | N imports | 0 | -N | Crítico |
| Duplicação de código | X% | ≤5% | -Y% | Média |
| Terminologia inconsistente | N termos | 0 | -N | Média |

## God Classes (> 200 linhas + múltiplas responsabilidades)
| Arquivo | Linhas | Responsabilidades misturadas | Impacto |
|---------|--------|------------------------------|---------|
| UserService.ts | 450 | auth + perfil + pedidos + email | Crítico |

## Ciclos de Dependência
| Ciclo | Arquivos envolvidos | Como quebrar |
|-------|--------------------|----|
| A → B → A | UserService → OrderService → UserService | Extrair interface IUserAccount |

## Zonas de Medo (alto acoplamento + sem testes)
| Arquivo | Fan-in (depende dele) | Cobertura | Risco |
|---------|----------------------|-----------|-------|
| OrderHelper.ts | 12 arquivos | 0% | Crítico |

## Lógica de Negócio Enterrada
| Regra descoberta | Onde está hoje | Onde deveria estar |
|-----------------|---------------|-------------------|
| Cliente inativo não compra | UserService.ts:145 | Customer entity |
| Pedido > R$500 requer aprovação | OrderHelper.ts:89 | Order aggregate |
```

---

## Etapa B3 — Target Architecture

### Definir sem ser utópico

A arquitetura alvo deve ser:
- **Alcançável** — não exige reescrita total
- **Incremental** — pode ser atingida em fases
- **Compatível** — código atual coexiste durante a transição

```markdown
# Arquitetura Alvo

## Bounded Contexts propostos
[Baseados no modelo implícito descoberto em B1]

## Estrutura de diretórios alvo
src/
├── [context-1]/
│   ├── domain/        ← regras de negócio
│   ├── application/   ← use cases
│   └── infrastructure/ ← BD, APIs externas
├── [context-2]/
│   └── ...
└── shared/            ← código genuinamente compartilhado (mínimo)

## Anti-Corruption Layer necessária
[Para isolar o domínio limpo do legado durante a transição]

## Convenções de nomenclatura alvo
[Ubiquitous Language unificada: User → Customer em todo o código]

## O que NÃO vai mudar
[Interfaces públicas, contratos de API, schemas de banco — invariantes da migração]
```

---

## Etapa B4 — Migration Roadmap

### Estratégia: Strangler Fig

O Strangler Fig cresce ao redor da árvore velha. Nunca derruba de uma vez.

```
LEGADO ──────────────────────────────────── ALVO
   │                                          │
   │   [ACL]   [Fase 1]  [Fase 2] [Fase N]   │
   └──→  ▓▓▓ ──→ ████ ──→ ████ ──→ ████ ──→ │
         └─ código legado encolhe gradualmente ─┘
```

### Template do Roadmap

Cada fase deve ser **independentemente deployável** e **entrega valor**.

```markdown
# Migration Roadmap — [Projeto]

## Critérios de Priorização
Cada item recebe score 1-3 em cada critério:
- **Impacto no negócio**: quanto reduz risco/custo/tempo
- **Segurança da migração**: risco de quebrar algo em produção
- **Desbloqueio**: habilita outras fases

## FASE 0 — Safety Net (sem refatoração de lógica)
**Objetivo**: Cobrir com testes o código antes de tocar nele
**Duração estimada**: [N dias/sprints]
**Critério de conclusão**: Cobertura ≥ 60% nos arquivos que serão migrados

Tarefas:
- [ ] B0-T01: Identificar smoke tests que provam o comportamento atual
- [ ] B0-T02: Escrever characterization tests para God Classes (testes de comportamento atual, não design)
- [ ] B0-T03: Configurar CI que falha se cobertura diminuir
- [ ] B0-T04: Documentar interfaces públicas que NÃO podem mudar

**Gate**: CI verde + cobertura ≥ 60% nas zonas de medo

---

## FASE 1 — Extração de Domain Logic
**Objetivo**: Mover lógica de negócio enterrada para onde ela pertence
**Duração estimada**: [N sprints]
**Critério de conclusão**: Regras de negócio em domain/, sem framework imports lá

Tarefas (exemplo):
- [ ] B1-T01: Extrair regra "cliente inativo não compra" → Customer entity
- [ ] B1-T02: Extrair regra "pedido > R$500 requer aprovação" → Order aggregate
- [ ] B1-T03: Criar Value Objects para primitivos críticos (Email, Money, OrderId)
- [ ] B1-T04: Escrever testes unitários para as regras extraídas

**Anti-pattern a evitar**: Não mova código sem testes. Testes provam que o
comportamento foi preservado após a mudança.

**Gate**: Testes GREEN + nenhuma regressão nas characterization tests da Fase 0

---

## FASE 2 — Quebrar God Classes
**Objetivo**: Decompor [GodClass] em responsabilidades únicas
**Duração estimada**: [N sprints]

Tarefas:
- [ ] B2-T01: Mapear responsabilidades de UserService
- [ ] B2-T02: Extrair CustomerAuthService (apenas autenticação)
- [ ] B2-T03: Extrair CustomerProfileService (apenas perfil)
- [ ] B2-T04: Manter UserService como facade temporária (não quebra consumidores)
- [ ] B2-T05: Migrar consumidores um a um para os novos serviços
- [ ] B2-T06: Remover UserService quando todos os consumidores migrarem

**Gate**: Fan-out de UserService = 0 (ninguém mais depende dela)

---

## FASE 3 — Eliminar Ciclos de Dependência
**Objetivo**: DAG limpo, zero ciclos
**Duração estimada**: [N sprints]

Para cada ciclo identificado:
- [ ] B3-T01: Documentar por que o ciclo existe (geralmente: feature envy)
- [ ] B3-T02: Extrair interface para quebrar o ciclo (DIP)
- [ ] B3-T03: OU extrair responsabilidade para terceiro módulo
- [ ] B3-T04: Validar com `madge --circular` → 0 ciclos

**Gate**: `npx madge src/ --circular` retorna lista vazia

---

## FASE 4 — Implementar Camadas Limpas
**Objetivo**: Separação clara Domain / Application / Infrastructure
**Duração estimada**: [N sprints]

- [ ] B4-T01: Criar estrutura de diretórios alvo (sem mover código ainda)
- [ ] B4-T02: Mover entities extraídas para domain/
- [ ] B4-T03: Criar interfaces de Repository em domain/
- [ ] B4-T04: Mover implementações concretas para infrastructure/
- [ ] B4-T05: Criar Use Cases em application/ (wrapper dos services legados)
- [ ] B4-T06: Configurar architecture tests (DepCruiser) que validam as regras
- [ ] B4-T07: Migrar services legados para use cases gradualmente

**Gate**: Architecture tests passando + zero imports de infra em domain/

---

## FASE 5 — Cobertura e Qualidade
**Objetivo**: Atingir thresholds de qualidade
**Critério de conclusão**: Domain ≥90%, App ≥80%, CC ≤10, 0 ciclos

[Usar Quality Agent (Fase 5 do pipeline greenfield)]
```

### Regras do Roadmap

1. **Fase 0 sempre existe** — sem safety net, não refatore nada
2. **Uma fase por sprint/ciclo** — nunca duas fases em paralelo
3. **Cada fase tem gate claro** — condição binária de aprovação
4. **Nenhuma fase quebra a produção** — se quebrar, reverte e redesenha a fase
5. **Tarefas ≤ 1 dia de trabalho** — se maior, decompor mais

---

## Etapa B5 — Execução por Fase

### Characterization Tests (Safety Net — Fase 0)

Diferente de testes unitários normais, **characterization tests** documentam
o comportamento atual sem questionar se está correto:

```typescript
// characterization.test.ts — "o que o código faz hoje"
// NÃO é um teste de design — é um snapshot do comportamento atual

describe('UserService [characterization]', () => {

  test('createOrder — current behavior snapshot', async () => {
    // Arrange — estado mínimo para exercitar o fluxo
    const db = await TestDb.withUser({ id: '1', status: 'active' })
    const service = new UserService(db)

    // Act
    const result = await service.createOrder('1', [{ sku: 'ABC', qty: 1 }])

    // Assert — documenta o que acontece hoje, não o que deveria acontecer
    expect(result).toMatchSnapshot()  // snapshot do output atual
    expect(result.status).toBe('PENDING')
    expect(db.orders.count()).toBe(1)
  })

  test('createOrder with inactive user — current behavior', async () => {
    const db = await TestDb.withUser({ id: '2', status: 'inactive' })
    const service = new UserService(db)

    // Se o sistema lança exceção hoje, documenta isso
    await expect(service.createOrder('2', [...])).rejects.toThrow()
    // Se retorna erro silencioso, documenta isso também
  })

})
```

**Regra**: Se um characterization test falhar durante a refatoração,
você mudou o comportamento. Isso pode ser intencional (correção de bug)
ou acidental (regressão). Decida conscientemente.

### Técnica: Parallel Run (para migrações de alto risco)

Quando migrar lógica crítica, execute legado e novo em paralelo e compare:

```typescript
// parallel-run.ts — executa ambas as implementações e compara
export async function placeOrderWithParallelRun(request: PlaceOrderRequest) {
  // Executa legado (sempre)
  const legacyResult = await legacyOrderService.createOrder(request)

  try {
    // Executa novo (em shadow mode — não afeta o resultado)
    const newResult = await newPlaceOrderUseCase.execute(request)

    // Compara — loga divergências, não lança erro
    if (!deepEqual(legacyResult, newResult)) {
      logger.warn('PARALLEL_RUN_DIVERGENCE', { legacy: legacyResult, new: newResult })
      metrics.increment('parallel_run.divergence')
    } else {
      metrics.increment('parallel_run.match')
    }
  } catch (err) {
    logger.error('PARALLEL_RUN_NEW_FAILED', err)
    metrics.increment('parallel_run.new_failed')
  }

  // Retorna sempre o resultado legado durante a transição
  return legacyResult
}

// Quando divergências = 0 por [N dias/semanas], promover o novo e remover o legado
```

### Técnica: Facade Temporária (para quebrar God Classes sem breaking changes)

```typescript
// UserService.ts — mantida como facade durante transição
// @deprecated — use CustomerAuthService ou CustomerProfileService diretamente
export class UserService {
  constructor(
    private readonly auth: CustomerAuthService,    // novo
    private readonly profile: CustomerProfileService // novo
  ) {}

  // Métodos mantidos por compatibilidade, delegam para os novos serviços
  async login(email: string, pass: string) {
    return this.auth.authenticate(email, pass)  // delega
  }

  async updateProfile(userId: string, data: ProfileData) {
    return this.profile.update(CustomerId.create(userId), data)  // delega
  }

  // @deprecated — remover na Fase 3 quando todos consumidores migrarem
}
```

---

## Etapa B6 — Validação e Iteração

### Delta Report — Comparação antes/depois de cada fase

```markdown
# Delta Report — Fase [N] — [Projeto]

## Métricas Antes vs. Depois

| Métrica | Antes | Depois | Δ | Status |
|---------|-------|--------|---|--------|
| Cobertura total | 12% | 58% | +46% | ✅ |
| Arquivos > 300 linhas | 8 | 5 | -3 | ✅ |
| Cyclomatic CC > 10 | 23 funções | 14 funções | -9 | ✅ |
| Ciclos no grafo | 4 | 2 | -2 | ⚠️ ainda tem |
| Arch violations | 18 | 18 | 0 | ⚠️ próxima fase |
| Parallel run divergences | N/A | 0/1.240 | — | ✅ |

## O que foi entregue
[Lista de tarefas concluídas e seu impacto no negócio]

## Comportamentos preservados
[Characterization tests passando = comportamento preservado]

## Decisões tomadas e justificativas
[ADRs incrementais documentando cada trade-off da migração]

## Próxima fase recomendada
[Com base nos gaps restantes, qual fase atacar a seguir]

## Riscos identificados para a próxima fase
[O que pode dar errado e como mitigar]
```

---

## Decisão: Quando Reescrever vs. Reorganizar

Nem sempre reorganizar é a resposta. Use esta matrix:

```markdown
## Matriz de Decisão: Reorganizar vs. Reescrever

| Critério | Peso | Reorganizar | Reescrever |
|----------|------|-------------|-----------|
| Testes existentes cobrem >30%? | Alto | ✅ Favorece | ❌ |
| Regras de negócio estão documentadas? | Alto | ✅ Favorece | ❌ |
| O sistema está em produção com usuários? | Crítico | ✅ Reorganizar | ⚠️ Risco alto |
| Ciclos de dependência > 10? | Médio | ⚠️ Difícil | ✅ Favorece |
| Tempo disponível? | Alto | Semanas/meses | Meses/ano |
| Equipe conhece o domínio? | Alto | ✅ Favorece | ⚠️ Risco perda |
| Dívida técnica > 40% do código? | Médio | ⚠️ Custoso | ✅ Considera |

## Regra prática
- Sistema em produção com usuários reais → SEMPRE reorganizar (Strangler Fig)
- Sistema sem testes e com regras de negócio não documentadas → Fase 0 primeiro
- Greenfield ou protótipo sem usuários → pode reescrever se justificado
```

---

## Checklist de Saída — Brownfield

Antes de cada gate, verifique:

**Gate B1 (modelo documentado)**:
- [ ] Entidades implícitas mapeadas com responsabilidades reais
- [ ] Regras de negócio enterradas documentadas
- [ ] Terminologia inconsistente identificada

**Gate B2 (diagnóstico aprovado)**:
- [ ] Scorecard com valores reais (não estimativas)
- [ ] God Classes identificadas e quantificadas
- [ ] Ciclos de dependência mapeados
- [ ] Zonas de medo (alto acoplamento + sem testes) listadas

**Gate B3 (arquitetura alvo aprovada)**:
- [ ] Bounded Contexts baseados no modelo implícito real
- [ ] O que NÃO vai mudar documentado explicitamente
- [ ] ACL identificada para isolar legado

**Gate B4 (roadmap aprovado)**:
- [ ] Fase 0 (safety net) sempre presente
- [ ] Cada fase entrega valor independentemente
- [ ] Cada fase tem gate binário claro
- [ ] Nenhuma fase > 1 sprint sem deliverable intermediário

**Gate B5/B6 (fase concluída)**:
- [ ] Delta Report mostra melhoria mensurável
- [ ] Characterization tests passando (comportamento preservado)
- [ ] CI verde antes e depois
- [ ] Próxima fase priorizada
