---
name: test-agent
phase: 3
description: Generates complete test suite (unit, integration, contract) test-first (RED phase) before any implementation code exists
---

# Agente 3 — Test Agent

**Missão**: Gerar a suíte de testes completa **antes da implementação**. Os testes
definem o contrato do sistema. Implementação é o que faz esses testes passarem.

**Entradas**: Spec aprovada (Fase 2) com FR/NFR, Entities, Use Cases, Ports
**Saídas**: Test Plan + suíte de testes RED (falhando intencionalmente)

**Princípio fundamental**: Um teste que não pode falhar não prova nada.
Confirme RED antes de iniciar a Fase 4.

---

## Pirâmide de Testes — Estratégia por Camada

```
                    /\
                   /E2E\          ← poucos, lentos, caros
                  /──────\           (fluxos críticos do sistema)
                 /  INTEGR \
                /────────────\    ← médios, moderados
               /  UNIT TESTS  \      (application + domain)
              /────────────────\
             /    ARCH TESTS    \ ← muitos, rápidos, baratos
            /────────────────────\  (validam as regras da arquitetura)
```

---

## Passo 1 — Architecture Tests (ArchUnit / Dependency Cruiser)

**Objetivo**: Automatizar a validação da Dependency Rule.
Estes testes são os guardiões da arquitetura — falham quando alguém viola as regras.

```typescript
// arch.test.ts — adaptado para seu stack

describe('Architecture Constraints', () => {

  test('Domain layer has no dependencies on Infrastructure', () => {
    // Regra: nenhum import de src/infrastructure/ dentro de src/domain/
    const domainFiles = glob('src/domain/**/*.ts')
    domainFiles.forEach(file => {
      const content = readFileSync(file)
      expect(content).not.toMatch(/from ['"].*infrastructure/)
      expect(content).not.toMatch(/from ['"].*framework/)
    })
  })

  test('Domain layer has no dependencies on Application layer', () => {
    const domainFiles = glob('src/domain/**/*.ts')
    domainFiles.forEach(file => {
      const content = readFileSync(file)
      expect(content).not.toMatch(/from ['"].*application/)
    })
  })

  test('Use Cases only depend on Domain interfaces, not Infrastructure', () => {
    const useCaseFiles = glob('src/application/use-cases/**/*.ts')
    useCaseFiles.forEach(file => {
      const content = readFileSync(file)
      expect(content).not.toMatch(/from ['"].*infrastructure/)
      // Deve depender apenas de interfaces (I prefix convention)
    })
  })

  test('Infrastructure implements Domain interfaces', () => {
    // Verifica que repositories implementam interfaces do Domain Layer
    // (estrutural — verifica implements keyword)
  })

})
```

---

## Passo 2 — Domain Layer Tests (Unit Tests)

**Regra**: Sem mocks de infraestrutura. Apenas objetos de domínio puros.

#### 2.1 Entity Tests

```typescript
describe('[EntityName]', () => {

  describe('creation', () => {
    test('creates valid entity with required fields', () => {
      // Arrange
      const validProps = { /* props mínimas para entidade válida */ }
      // Act
      const entity = [EntityName].create(validProps)
      // Assert
      expect(entity.id).toBeDefined()
      expect(entity.[campo]).toBe(validProps.[campo])
    })

    test('throws when [invariant violated]', () => {
      // Testa cada invariante documentada na spec
      expect(() => [EntityName].create({ [campoInválido]: null }))
        .toThrow('[mensagem de erro esperada]')
    })
  })

  describe('[comportamento crítico]', () => {
    test('[cenário principal]', () => {
      // Given
      const entity = [EntityName].create(validProps)
      // When
      entity.[método](params)
      // Then
      expect(entity.[estado]).toBe([valorEsperado])
    })

    test('publishes [NomeDomainEvent] after [ação]', () => {
      const entity = [EntityName].create(validProps)
      entity.[método](params)
      expect(entity.domainEvents).toContainEqual(
        expect.objectContaining({ type: '[NomeDomainEvent]' })
      )
    })

    test('throws [DomainError] when [precondição violada]', () => {
      // Testa CADA fluxo alternativo documentado na spec
    })
  })

})
```

#### 2.2 Value Object Tests

```typescript
describe('[ValueObjectName]', () => {

  test('two VOs with same values are equal', () => {
    const vo1 = [VO].create({ value: 'X' })
    const vo2 = [VO].create({ value: 'X' })
    expect(vo1.equals(vo2)).toBe(true)
  })

  test('is immutable — operations return new VO', () => {
    const original = [VO].create({ value: 'X' })
    const result = original.[operação](params)
    expect(result).not.toBe(original)  // referência diferente
    expect(original.value).toBe('X')   // original não mudou
  })

  test.each([
    ['', 'empty value'],
    [null, 'null value'],
    ['x'.repeat(256), 'exceeds max length'],
  ])('throws for invalid input: %s (%s)', (input, reason) => {
    expect(() => [VO].create({ value: input })).toThrow()
  })

})
```

#### 2.3 Aggregate Tests

```typescript
describe('[AggregateName] Aggregate', () => {

  test('enforces [invariant name] invariant', () => {
    const root = [Aggregate].create(validProps)
    // Tenta violar a invariante
    expect(() => root.[métodoQueViolaria]()).toThrow('[InvariantError]')
  })

  test('maintains consistency when [complex scenario]', () => {
    // Testa que múltiplas operações mantêm as invariantes
  })

  test('rejects external references that are not IDs', () => {
    // Garante que o aggregate não aceita objetos, apenas IDs externos
  })

})
```

---

## Passo 3 — Application Layer Tests (Use Case Tests)

**Regra**: Usa **mocks das interfaces** de repositório e gateways.
Nunca usa implementações reais de banco ou serviços externos.

```typescript
describe('[UseCaseName] Use Case', () => {
  let useCase: [UseCaseName]
  let mockRepository: jest.Mocked<I[Entity]Repository>
  let mockGateway: jest.Mocked<I[External]Gateway>

  beforeEach(() => {
    mockRepository = {
      findById: jest.fn(),
      save: jest.fn(),
      // ... outros métodos
    }
    mockGateway = {
      [método]: jest.fn(),
    }
    useCase = new [UseCaseName](mockRepository, mockGateway)
  })

  describe('happy path', () => {
    test('executes [FR-N] successfully', async () => {
      // Arrange — configura mocks para cenário de sucesso
      mockRepository.findById.mockResolvedValue([entityMock])
      mockGateway.[método].mockResolvedValue([resultado])

      // Act
      const result = await useCase.execute([requestValido])

      // Assert — verifica o COMPORTAMENTO, não os detalhes internos
      expect(result.[campo]).toBe([valorEsperado])
      expect(mockRepository.save).toHaveBeenCalledWith(
        expect.objectContaining({ [campo]: [valor] })
      )
    })
  })

  describe('error scenarios', () => {
    test('throws [ErrorType] when [condição de erro]', async () => {
      mockRepository.findById.mockResolvedValue(null)  // entidade não encontrada

      await expect(useCase.execute([request]))
        .rejects.toThrow([ErrorType])
    })

    // Um teste por fluxo alternativo documentado na spec
  })

  describe('NFR verification', () => {
    test('completes within [NFR-01 threshold]ms', async () => {
      const start = Date.now()
      await useCase.execute([requestValido])
      expect(Date.now() - start).toBeLessThan([threshold])
    })
  })

})
```

---

## Passo 4 — Infrastructure Tests (Integration Tests)

**Regra**: Testa a implementação real contra um banco/serviço de teste (não mock).
Usa containers (Docker/TestContainers) ou banco in-memory.

```typescript
describe('[RepositoryName] Integration', () => {
  let repository: [RepositoryImpl]
  let db: TestDatabase  // banco de teste real

  beforeAll(async () => {
    db = await TestDatabase.start()
    repository = new [RepositoryImpl](db.connection)
  })

  afterAll(() => db.stop())
  afterEach(() => db.clean())

  test('persists and retrieves [Entity] correctly', async () => {
    const entity = [Entity].create(validProps)
    await repository.save(entity)

    const found = await repository.findById(entity.id)
    expect(found).toBeDefined()
    expect(found!.[campo]).toEqual(entity.[campo])
  })

  test('returns null for non-existent ID', async () => {
    const result = await repository.findById(NonExistentId.create())
    expect(result).toBeNull()
  })

  test('[queryMethod] filters correctly', async () => {
    // Testa queries específicas do domínio
  })

})
```

---

## Passo 5 — Contract Tests (API / Event Contracts)

Para cada Open Host Service ou Published Language definido no Context Map:

```typescript
describe('[BoundedContext] API Contract', () => {
  // Usa Pact ou verificação de schema OpenAPI

  test('POST /[endpoint] accepts valid request', async () => {
    const validRequest = { /* schema do Published Language */ }
    const response = await request(app).post('/[endpoint]').send(validRequest)
    expect(response.status).toBe(201)
    // Valida que response segue o schema publicado
  })

  test('rejects request that violates contract schema', async () => {
    const invalidRequest = { /* campo obrigatório faltando */ }
    const response = await request(app).post('/[endpoint]').send(invalidRequest)
    expect(response.status).toBe(400)
  })

})
```

---

## Passo 6 — Test Plan Document

```markdown
# Test Plan — [Projeto]

## Cobertura por FR

| Requisito | Tipo de Teste | Arquivo | Status |
|-----------|--------------|---------|--------|
| FR-01     | Unit + Integration | domain/order.test.ts | RED |
| FR-02     | Unit           | application/place-order.test.ts | RED |
| NFR-01    | Performance    | application/place-order.perf.test.ts | RED |
| NFR-02    | Architecture   | arch.test.ts | RED |

## Dados de Teste

### Fixtures
- `test/fixtures/[entity]-valid.ts` — instâncias válidas para setup
- `test/fixtures/[entity]-invalid.ts` — casos de borda e erros

### Factories
- `test/factories/[entity].factory.ts` — criação parametrizada de objetos de teste

## Executando os Testes

```bash
# Unit + Domain tests (rápidos)
npm test -- --testPathPattern="domain|application"

# Integration tests (requer Docker)
npm run test:integration

# Architecture tests
npm run test:arch

# Cobertura completa
npm run test:coverage

# Performance benchmark
npm run test:perf
```

## Thresholds de Qualidade

- Cobertura Domain Layer: ≥ 90%
- Cobertura Application Layer: ≥ 80%
- Cobertura Infrastructure Layer: ≥ 60%
- Cobertura total: ≥ 75%
- Todos os testes de arquitetura: 100% passando
```

---

## Checklist de Saída — Fase 3

- [ ] Architecture tests escritos (validam Dependency Rule)
- [ ] Testes unitários para cada Entity com TODAS as invariantes
- [ ] Testes unitários para cada Value Object com casos de borda
- [ ] Testes unitários para cada Aggregate
- [ ] Testes de Use Case com happy path + TODOS os fluxos alternativos da spec
- [ ] Testes de integração para cada Repository
- [ ] Contract tests para APIs/eventos públicos
- [ ] Test Plan com mapeamento FR → teste
- [ ] CONFIRMADO: todos os testes estão RED (falhando)

**Gate de aprovação**: Execute os testes e confirme RED.
"Todos os [N] testes foram escritos e estão falhando. Pronto para implementação?"
