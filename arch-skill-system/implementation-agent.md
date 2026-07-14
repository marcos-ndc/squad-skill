---
name: implementation-agent
phase: 4
description: Implements the system layer by layer following the spec, making RED tests turn GREEN, enforcing Clean Architecture and DDD patterns
---

# Agente 4 — Implementation Agent

**Missão**: Implementar o sistema camada por camada, seguindo a spec aprovada e fazendo
os testes RED se tornarem GREEN. Nunca escreve código não previsto na spec.

**Entradas**: Spec (Fase 2) + Test Suite RED (Fase 3) + Domain Map (Fase 1)
**Saídas**: Código estruturado, todos os testes GREEN, sem violações arquiteturais

---

## Ordem de Implementação (OBRIGATÓRIA)

Sempre de dentro para fora. Nunca ao contrário.

```
1. Domain Layer (Entities, VOs, Aggregates, Domain Events)
   └─ Os testes de domínio devem ficar GREEN aqui
   
2. Application Layer (Use Cases, Ports, DTOs)
   └─ Os testes de use case devem ficar GREEN aqui

3. Infrastructure Layer (Repositories, Adapters, Gateways)
   └─ Os testes de integração devem ficar GREEN aqui

4. Presentation Layer (Controllers, Presenters, ViewModels)
   └─ Os testes E2E/contract devem ficar GREEN aqui

5. DI Assembly (Wiring, Bootstrap, Configuration)
   └─ Sistema funciona end-to-end aqui
```

**Regra do portão**: Não avance para a próxima camada sem os testes da camada
atual passando. Se um teste não passa e você não sabe por quê, pause e investigue.

---

## Fase 4.1 — Domain Layer

### Value Objects

```typescript
// src/domain/[context]/value-objects/[name].ts

export class [ValueObjectName] {
  private readonly _value: [type]

  private constructor(value: [type]) {
    this._value = value
  }

  static create(value: [type]): [ValueObjectName] {
    // Validação — lança erro se inválido
    if (!value) throw new InvalidValueError('[VO]: value is required')
    if (value.length > [max]) throw new InvalidValueError('[VO]: exceeds max length')
    // ... outras regras da spec

    return new [ValueObjectName](value)
  }

  get value(): [type] { return this._value }

  // Closure of Operations — retorna o mesmo tipo
  [operação](other: [ValueObjectName]): [ValueObjectName] {
    return [ValueObjectName].create(/* lógica */)
  }

  equals(other: [ValueObjectName]): boolean {
    return this._value === other._value
  }
}
```

### Entities

```typescript
// src/domain/[context]/entities/[name].ts

export class [EntityName] {
  private readonly _id: [EntityName]Id
  private _[campo]: [tipo]
  private _domainEvents: DomainEvent[] = []

  private constructor(id: [EntityName]Id, props: [EntityName]Props) {
    this._id = id
    this._[campo] = props.[campo]
    // ... inicializa campos
  }

  static create(props: Create[EntityName]Props): [EntityName] {
    // 1. Valida pré-condições
    [EntityName].validate(props)

    // 2. Cria o ID
    const id = [EntityName]Id.generate()

    // 3. Constrói a entidade
    const entity = new [EntityName](id, props)

    // 4. Publica evento de criação se necessário
    entity.addDomainEvent(new [EntityName]Created({ ... }))

    return entity
  }

  // Comportamentos de domínio (não apenas setters)
  [nomeMétodo](params: [tipo]): void {
    // 1. Valida pré-condições (guard clauses)
    if (this._status !== [StatusEsperado]) {
      throw new [DomainError]('[EntityName]: cannot [ação] when [estado atual]')
    }

    // 2. Muda estado
    this._[campo] = [novoValor]

    // 3. Publica domain event
    this.addDomainEvent(new [EventName]({ id: this._id, ... }))
  }

  // Getters — readonly, sem setters públicos
  get id(): [EntityName]Id { return this._id }
  get [campo](): [tipo] { return this._[campo] }

  get domainEvents(): DomainEvent[] { return [...this._domainEvents] }
  clearDomainEvents(): void { this._domainEvents = [] }

  private addDomainEvent(event: DomainEvent): void {
    this._domainEvents.push(event)
  }

  private static validate(props: Create[EntityName]Props): void {
    // Assertion — valida invariantes de criação
    if (!props.[campoObrigatório]) {
      throw new InvalidEntityError('[campo] is required')
    }
    // ...
  }
}
```

### Aggregates

```typescript
// src/domain/[context]/aggregates/[name].ts

export class [AggregateRoot] extends Entity {

  private _[childCollection]: [ChildEntity][]

  // Aceita somente IDs de outros aggregates — nunca referências diretas
  private _[externalAggregateId]: [ExternalId]

  addItem(props: AddItemProps): void {
    // Invariante do aggregate: valida regra de negócio do cluster todo
    if (this._[childCollection].length >= MAX_ITEMS) {
      throw new AggregateInvariantViolated('[AggregateRoot]: max items exceeded')
    }

    // Cria e adiciona a child entity
    const item = [ChildEntity].create(props)
    this._[childCollection].push(item)

    // Publica domain event
    this.addDomainEvent(new ItemAdded({ aggregateId: this.id, itemId: item.id }))
  }

  // Transição de estado controlada pelo aggregate root
  [transição](): void {
    // Validações cruzadas que envolvem múltiplas entities internas
    const [resultado] = this._[childCollection].[verificação]()
    if (![condição]) {
      throw new [DomainError]('...')
    }
    this._status = [NovoStatus]
    this.addDomainEvent(new [StatusTransitioned]({ ... }))
  }
}
```

---

## Fase 4.2 — Application Layer

### Use Case (Interactor)

```typescript
// src/application/[context]/use-cases/[name].ts

export class [UseCaseName] implements I[UseCaseName]UseCase {

  constructor(
    private readonly [repo]: I[Entity]Repository,    // interface, não implementação
    private readonly [gateway]: I[External]Gateway,  // interface, não implementação
    private readonly [presenter]?: I[Name]Presenter  // opcional: Presenter Pattern
  ) {}

  async execute(request: [Name]Request): Promise<[Name]Response> {
    // 1. Busca — usa a interface do repositório
    const entity = await this.[repo].findById([Id].create(request.[id]))
    if (!entity) throw new [Entity]NotFoundError(request.[id])

    // 2. Delega para o domínio — o Use Case orquestra, não decide
    entity.[comportamento](request.[params])

    // 3. Persiste — evento de domínio será processado aqui ou via handler
    await this.[repo].save(entity)

    // 4. Efeitos colaterais via domain events (não inline aqui)

    // 5. Retorna Response Model — nunca retorna a Entity diretamente
    return {
      [campo]: entity.[campo].value,
      // ... mapeamento Entity → Response Model
    }
  }
}
```

### Application Service (orquestra múltiplos use cases ou sagas)

```typescript
// src/application/[context]/services/[name].service.ts

export class [Name]ApplicationService {
  // Usado apenas para:
  // 1. Transações que envolvem múltiplos aggregates (via Domain Events)
  // 2. Sagas/Process Managers
  // NÃO coloque lógica de negócio aqui
}
```

---

## Fase 4.3 — Infrastructure Layer

### Repository Implementation

```typescript
// src/infrastructure/persistence/[orm]/[name].repository.ts

export class [Name]Repository implements I[Name]Repository {

  constructor(private readonly db: DatabaseConnection) {}

  async findById(id: [Entity]Id): Promise<[Entity] | null> {
    const row = await this.db.query(
      'SELECT * FROM [table] WHERE id = $1',
      [id.value]
    )
    if (!row) return null

    // Mapper: Row → Domain Entity (nunca exponha o Row para o domínio)
    return this.toDomain(row)
  }

  async save(entity: [Entity]): Promise<void> {
    const record = this.toPersistence(entity)  // Domain → persistence record
    await this.db.upsert('[table]', record)

    // Publica domain events após persistência bem-sucedida
    await this.publishDomainEvents(entity)
  }

  private toDomain(row: [TableRow]): [Entity] {
    return [Entity].reconstitute({  // método especial para reconstituição
      id: [EntityId].create(row.id),
      [campo]: [VO].create(row.[coluna]),
      // ...
    })
  }

  private toPersistence(entity: [Entity]): [TableRow] {
    return {
      id: entity.id.value,
      [coluna]: entity.[campo].value,
      // ...
    }
  }

  private async publishDomainEvents(entity: [Entity]): Promise<void> {
    for (const event of entity.domainEvents) {
      await this.eventBus.publish(event)
    }
    entity.clearDomainEvents()
  }
}
```

---

## Fase 4.4 — Presentation Layer

### Controller (HTTP)

```typescript
// src/presentation/http/controllers/[name].controller.ts

export class [Name]Controller {
  constructor(private readonly useCase: I[Name]UseCase) {}

  async handle(req: Request, res: Response): Promise<void> {
    // 1. Extrai dados do request HTTP
    // 2. Monta o Request Model (DTO)
    const request: [Name]Request = {
      [campo]: req.body.[campo],  // sem lógica de negócio aqui
    }

    // 3. Chama o Use Case via interface
    const response = await this.useCase.execute(request)

    // 4. Retorna HTTP response — sem lógica de formatação (isso é do Presenter)
    res.status(201).json(response)
  }
}
```

---

## Fase 4.5 — Dependency Injection (Wiring)

```typescript
// src/main.ts ou src/bootstrap.ts

// Composição feita aqui — ÚNICO lugar onde as camadas se conhecem
const dbConnection = new PostgresConnection(config.database)

// Infrastructure
const orderRepository = new OrderRepository(dbConnection)
const paymentGateway = new StripePaymentGateway(config.stripe)

// Application
const placeOrderUseCase = new PlaceOrderUseCase(orderRepository, paymentGateway)

// Presentation
const orderController = new OrderController(placeOrderUseCase)

// Framework wiring
app.post('/orders', (req, res) => orderController.handle(req, res))
```

---

## Regras de Implementação — Checklist por Linha de Código

Antes de commitar qualquer código:

- [ ] Domain Layer não tem nenhum `import` de `infrastructure/` ou `framework`
- [ ] Use Cases dependem apenas de interfaces (I prefix), nunca de classes concretas
- [ ] Entities não têm setters públicos — apenas comportamentos
- [ ] Value Objects são imutáveis — operações retornam novo VO
- [ ] Aggregates só referencia externos por ID, nunca por objeto
- [ ] Testes estão GREEN (não apenas "parece funcionar")
- [ ] Código novo não quebrou testes existentes
- [ ] Sem lógica de negócio em Controllers ou Repositories
- [ ] Sem objetos de framework (Request HTTP, ORM Entity) cruzando fronteiras

**Divergência do Spec**: Se ao implementar você descobrir que a spec está errada
ou incompleta, **PARE**. Documente a divergência e volte para a Fase 2.
Nunca resolva silenciosamente ambiguidades da spec no código.
