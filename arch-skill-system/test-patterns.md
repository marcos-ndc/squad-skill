# Test Patterns Reference

## Padrões por Tipo de Teste

### AAA (Arrange-Act-Assert)
Estrutura universal. Toda lógica de negócio deve usar este padrão.
```typescript
test('[cenário]', () => {
  // Arrange — prepara o estado inicial
  const entity = Order.create(validProps)
  
  // Act — executa o comportamento
  entity.addItem(itemProps)
  
  // Assert — verifica o resultado
  expect(entity.items).toHaveLength(1)
})
```

### Given-When-Then (BDD)
Para acceptance criteria — mapeia diretamente para spec.
```typescript
test('Given an active customer When placing order with valid items Then order is created with PENDING status', async () => {
  // Given
  const customer = Customer.create({ status: 'ACTIVE', ... })
  mockRepo.findById.mockResolvedValue(customer)
  
  // When
  const result = await placeOrderUseCase.execute({ customerId: customer.id.value, items: [...] })
  
  // Then
  expect(result.status).toBe('PENDING')
  expect(mockRepo.save).toHaveBeenCalledTimes(1)
})
```

### Object Mother
Factories de objetos de domínio para testes.
```typescript
// test/factories/order.mother.ts
export class OrderMother {
  static valid(): Order {
    return Order.create({ customerId: CustomerId.generate(), items: [OrderItemMother.valid()] })
  }
  
  static withItems(count: number): Order {
    const order = OrderMother.valid()
    Array.from({ length: count }).forEach(() => order.addItem(OrderItemMother.valid()))
    return order
  }
  
  static cancelled(): Order {
    const order = OrderMother.valid()
    order.cancel('test reason')
    return order
  }
}
```

### Test Data Builder
Builder pattern para casos complexos.
```typescript
// test/builders/order.builder.ts
export class OrderBuilder {
  private props = { status: 'PENDING', items: [] }
  
  withStatus(status: OrderStatus): this { this.props.status = status; return this }
  withItem(item: OrderItem): this { this.props.items.push(item); return this }
  
  build(): Order { return Order.create(this.props) }
}
```

### Contract Test (API Consumer)
```typescript
// Testa que seu código funciona com a API do Provider
describe('OrderAPI Contract (Consumer)', () => {
  test('POST /orders returns expected shape', async () => {
    // Usa Pact ou validação de JSON Schema
    const response = await fetch('/orders', { method: 'POST', body: validOrder })
    
    // Valida contra o schema publicado
    expect(response.status).toBe(201)
    expect(response.body).toMatchSchema(createOrderResponseSchema)
  })
})
```

### Parameterized Tests (Table Driven)
Para testar múltiplas variações de uma regra.
```typescript
describe('Money.create validation', () => {
  test.each([
    // [input, expectedError]
    [{ amount: -1, currency: 'BRL' }, 'Amount must be non-negative'],
    [{ amount: 0.001, currency: 'BRL' }, 'Amount exceeds decimal precision'],
    [{ amount: 100, currency: 'INVALID' }, 'Invalid currency code'],
    [{ amount: null, currency: 'BRL' }, 'Amount is required'],
  ])('throws for invalid input: %o → %s', (input, expectedMessage) => {
    expect(() => Money.create(input)).toThrow(expectedMessage)
  })
})
```

---

## Anti-Padrões de Teste a Evitar

### ❌ Testing Implementation Details
```typescript
// Ruim — testa internals
expect(order._items).toHaveLength(1)  // campo privado
expect(repository.db.query).toHaveBeenCalled()  // detalhe de infra

// Bom — testa comportamento
expect(order.items).toHaveLength(1)  // comportamento público
expect(repository.save).toHaveBeenCalledWith(expect.objectContaining({ id: order.id }))
```

### ❌ Overspecification (Mock Hell)
```typescript
// Ruim — 15 mocks para testar 1 comportamento
mockA.mockReturnValue(x); mockB.mockReturnValue(y); mockC.mockReturnValue(z)...

// Bom — mock apenas o que varia, use reais para o resto
const realOrder = Order.create(validProps)
const mockRepo = { save: jest.fn(), findById: jest.fn().mockResolvedValue(realOrder) }
```

### ❌ Magic Numbers sem Contexto
```typescript
// Ruim
expect(result.total).toBe(42.5)

// Bom
const ITEM_PRICE = 25.00
const QUANTITY = 2
const DISCOUNT = 7.50
expect(result.total).toBe(ITEM_PRICE * QUANTITY - DISCOUNT)
```

### ❌ Testes que Nunca Falham
```typescript
// Ruim — sempre passa, sem asserção real
test('creates order', () => {
  const order = Order.create(validProps)
  expect(order).toBeDefined()  // qualquer objeto passa aqui
})

// Bom — assertivo
test('creates order with PENDING status', () => {
  const order = Order.create(validProps)
  expect(order.status).toBe(OrderStatus.PENDING)
  expect(order.items).toHaveLength(0)
  expect(order.total.value).toBe(0)
})
```
