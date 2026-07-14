# Migration Patterns Reference

Padrões específicos para reorganização de projetos existentes.
Use junto com `agents/brownfield-agent.md`.

---

## 1. Strangler Fig

**Quando usar**: Migração de qualquer sistema em produção com usuários reais.

**Conceito**: O código novo cresce ao redor do legado. O legado encolhe à medida que
funcionalidades são migradas. Nunca há um "big bang" de substituição.

```
Etapa 1: Legado intacto, novo código começa a existir
  [LEGADO ████████████████████]
  [NOVO   ]

Etapa 2: Novo código cresce, legado encolhe
  [LEGADO ████████████   ]
  [NOVO   ████████       ]

Etapa 3: Legado removido
  [NOVO   ████████████████████]
```

**Implementação prática**:

```typescript
// router.ts — ponto de entrada que escolhe entre legado e novo
export async function handleRequest(req: Request): Promise<Response> {
  // Feature flag: percentual de tráfego migrando gradualmente
  if (featureFlags.isEnabled('new-order-flow', req.userId)) {
    return newOrderController.handle(req)   // novo
  }
  return legacyOrderController.handle(req) // legado
}
```

**Regras**:
- Migre uma funcionalidade por vez, nunca módulos inteiros de uma vez
- Mantenha ambos funcionando durante toda a transição
- Use feature flags para controlar gradualmente o tráfego
- Remova o legado somente após 100% do tráfego estar no novo

---

## 2. Characterization Tests

**Quando usar**: Antes de QUALQUER refatoração de código sem testes.

**Conceito**: Documentam o comportamento atual, não o comportamento desejado.
Funcionam como uma rede de segurança: se um characterization test falhar após
uma mudança, você sabe que alterou o comportamento (intencional ou acidente).

```typescript
// characterization.test.ts
// NÃO questione se o comportamento está certo.
// Documente o que o código FAZ HOJE.

describe('[NomeClasse] — characterization', () => {

  test('snapshot do output atual', async () => {
    const result = await legacyService.doSomething(validInput)
    // Captura o output atual como "verdade"
    expect(result).toMatchSnapshot()
  })

  test('comportamento com input de borda', async () => {
    // Mesmo que o comportamento seja "errado" do ponto de vista de design,
    // documente o que acontece hoje
    const result = await legacyService.doSomething(edgeCaseInput)
    expect(result.status).toBe('ERROR')  // mesmo que devesse ser exceção
  })

})
```

**Quando um characterization test falha após sua mudança**:
1. Pare imediatamente
2. Verifique se foi intencional (correção de bug) ou acidental (regressão)
3. Se intencional: atualize o teste e documente a decisão
4. Se acidental: reverta e entenda o que causou a mudança

---

## 3. Parallel Run (Shadow Mode)

**Quando usar**: Migração de lógica de alto risco onde você precisa provar que
o novo se comporta igual ao legado antes de mudar o tráfego.

```typescript
export class ParallelRunOrderService {
  constructor(
    private legacy: LegacyOrderService,
    private newService: NewPlaceOrderUseCase,
    private metrics: MetricsService,
    private logger: Logger
  ) {}

  async placeOrder(request: PlaceOrderRequest): Promise<OrderResult> {
    // Sempre executa o legado (resultado canônico)
    const legacyResult = await this.legacy.createOrder(request)

    // Executa o novo em background (sem afetar o usuário)
    this.runShadow(request, legacyResult).catch(() => {})

    return legacyResult  // sempre retorna o resultado legado
  }

  private async runShadow(req: PlaceOrderRequest, expected: OrderResult): Promise<void> {
    try {
      const newResult = await this.newService.execute(req)

      if (this.isDivergent(expected, newResult)) {
        this.logger.warn('SHADOW_DIVERGENCE', { expected, actual: newResult, req })
        this.metrics.increment('shadow.divergence')
      } else {
        this.metrics.increment('shadow.match')
      }
    } catch (err) {
      this.logger.error('SHADOW_FAILED', err)
      this.metrics.increment('shadow.failed')
    }
  }

  private isDivergent(a: OrderResult, b: OrderResult): boolean {
    // Compare apenas os campos que importam para o negócio
    return a.orderId !== b.orderId || a.total !== b.total || a.status !== b.status
  }
}
```

**Critério para promover o novo**: Após N dias/semanas com:
- `shadow.divergence = 0`
- `shadow.failed = 0`
- `shadow.match > threshold_de_confianca`

---

## 4. Facade Temporária

**Quando usar**: Quebrar uma God Class sem causar breaking changes para os
consumidores existentes durante a transição.

```typescript
/**
 * @deprecated Facade temporária — use CustomerAuthService ou CustomerProfileService
 * Será removida na Fase 3 do Migration Roadmap (quando todos os consumidores migrarem)
 *
 * Consumidores restantes: [lista atualizada manualmente]
 * - OrderController (migrar até Sprint 8)
 * - AdminDashboard (migrar até Sprint 9)
 */
export class UserService {
  constructor(
    private readonly auth: CustomerAuthService,
    private readonly profile: CustomerProfileService,
    private readonly orders: OrderManagementService
  ) {}

  // Delegação — sem lógica aqui
  async login(email: string, password: string) {
    return this.auth.authenticate(email, password)
  }

  async getProfile(userId: string) {
    return this.profile.get(CustomerId.create(userId))
  }

  async createOrder(userId: string, items: OrderItem[]) {
    return this.orders.place(CustomerId.create(userId), items)
  }
}
```

**Regras da Facade**:
- Zero lógica — apenas delegação
- Marcada como `@deprecated` com prazo explícito
- Lista de consumidores atualizada manualmente
- Removida quando lista de consumidores estiver vazia

---

## 5. Anti-Corruption Layer (ACL) para Legado

**Quando usar**: Isolar código novo limpo de modelos legados durante a coexistência.

```typescript
// infrastructure/adapters/legacy/legacy-order.adapter.ts
// Traduz entre o modelo legado e o modelo de domínio limpo

export class LegacyOrderAdapter implements IOrderRepository {

  constructor(private readonly legacyDb: LegacyDatabase) {}

  async findById(id: OrderId): Promise<Order | null> {
    // Chama o legado
    const legacyRow = await this.legacyDb.query(
      `SELECT * FROM purchase_table WHERE purchase_id = ?`, // legado usa purchase_table!
      [id.value]
    )
    if (!legacyRow) return null

    // Traduz modelo legado → modelo de domínio limpo
    return Order.reconstitute({
      id: OrderId.create(legacyRow.purchase_id),
      customerId: CustomerId.create(legacyRow.user_id), // legado usa user_id!
      status: this.mapLegacyStatus(legacyRow.state),    // legado usa 'state', não 'status'
      total: Money.create(legacyRow.total_value, 'BRL'),
    })
  }

  async save(order: Order): Promise<void> {
    // Traduz modelo de domínio limpo → modelo legado
    await this.legacyDb.upsert('purchase_table', {
      purchase_id: order.id.value,
      user_id: order.customerId.value,
      state: this.mapToLegacyStatus(order.status),
      total_value: order.total.amount,
    })
  }

  private mapLegacyStatus(legacyState: string): OrderStatus {
    const map: Record<string, OrderStatus> = {
      'P': OrderStatus.PENDING,
      'A': OrderStatus.APPROVED,
      'C': OrderStatus.CANCELLED,
      'D': OrderStatus.DELIVERED,
    }
    return map[legacyState] ?? OrderStatus.UNKNOWN
  }
}
```

**Regra**: A ACL é temporária. Quando o código legado for completamente migrado,
a ACL é removida e o repositório concreto assume.

---

## 6. Extract and Override (para testes de código legado)

**Quando usar**: Código legado com dependências hardcoded impossíveis de mockar.

```typescript
// ANTES — impossível testar (new hardcoded)
class LegacyOrderService {
  async createOrder(data: any) {
    const db = new DatabaseConnection()      // hardcoded!
    const email = new EmailService()         // hardcoded!
    const payment = new PaymentProcessor()  // hardcoded!
    // ... lógica misturada com infraestrutura
  }
}

// APÓS EXTRACT — testável via subclasse ou injeção
class LegacyOrderService {
  protected createDb() { return new DatabaseConnection() }     // extraído
  protected createEmail() { return new EmailService() }       // extraído
  protected createPayment() { return new PaymentProcessor() } // extraído

  async createOrder(data: any) {
    const db = this.createDb()
    const email = this.createEmail()
    // ... mesma lógica, mas agora substituível em testes
  }
}

// Em teste — override sem mudar a produção
class TestableOrderService extends LegacyOrderService {
  protected createDb() { return mockDatabase }
  protected createEmail() { return mockEmail }
  protected createPayment() { return mockPayment }
}
```

---

## Sequência Segura de Refatoração

Para qualquer mudança em código legado, siga sempre:

```
1. ESCREVER characterization test cobrindo o comportamento atual
2. CONFIRMAR que o teste passa (verde)
3. FAZER a mudança (refatoração, extração, etc.)
4. CONFIRMAR que o characterization test ainda passa
5. SE falhar: reverter e entender o impacto antes de continuar
6. ADICIONAR testes unitários para o novo design
7. COMMITAR com mensagem rastreável ao item do Migration Roadmap
```

**Nunca pule o passo 1.** Sem characterization test, você não tem prova de que
preservou o comportamento — só esperança.
