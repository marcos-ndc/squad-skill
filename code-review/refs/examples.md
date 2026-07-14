# Exemplos — Problemas Comuns com Antes/Depois

## 1. Exception Swallowing 🚫
```typescript
// ❌
try {
  await emailService.send(userId);
} catch (e) { /* silently fail */ }

// ✅
try {
  await emailService.send(userId);
} catch (error) {
  logger.error('Failed to send notification', { userId, error });
  // decisão explícita: não é crítico, apenas logamos
}
```

## 2. SQL Injection 🚫
```typescript
// ❌ vulnerável
db.query(`SELECT * FROM users WHERE username = '${username}'`);

// ✅ seguro
db.query('SELECT * FROM users WHERE username = $1', [username]);
```

## 3. IDOR — Insecure Direct Object Reference 🚫
```typescript
// ❌ qualquer usuário acessa qualquer pedido
app.get('/orders/:id', auth, async (req, res) => {
  const order = await orderRepo.findById(req.params.id);
  res.json(order); // usuário A pode ver pedido do usuário B!
});

// ✅ verifica ownership
app.get('/orders/:id', auth, async (req, res) => {
  const order = await orderRepo.findById(req.params.id);
  if (!order) return res.status(404).json({ error: 'Not found' });
  if (order.userId !== req.user.id) return res.status(403).json({ error: 'Forbidden' });
  res.json(order);
});
```

## 4. Race Condition 🔴
```typescript
// ❌ check-then-act sem atomicidade
const stock = await productRepo.getStock(productId);
if (stock <= 0) throw new OutOfStockError();
await productRepo.decrementStock(productId); // outro req pode ter chegado aqui!

// ✅ transação atômica com lock
return db.transaction(async (trx) => {
  const product = await productRepo.findForUpdate(productId, trx); // SELECT FOR UPDATE
  if (product.stock <= 0) throw new OutOfStockError();
  await productRepo.decrementStock(productId, trx);
});
```

## 5. N+1 Query 🔴
```typescript
// ❌ 1 + N queries
const orders = await orderRepo.findAll();
return Promise.all(orders.map(o => ({ ...o, user: await userRepo.findById(o.userId) })));

// ✅ 2 queries no total
const orders = await orderRepo.findAll();
const userIds = [...new Set(orders.map(o => o.userId))];
const users = await userRepo.findByIds(userIds);
const usersMap = new Map(users.map(u => [u.id, u]));
return orders.map(o => ({ ...o, user: usersMap.get(o.userId) }));
```

## 6. Floating Promise 🔴
```typescript
// ❌ erro descartado silenciosamente → crash do processo
function handleWebhook(req, res) {
  processWebhookAsync(req.body); // sem await e sem .catch()!
  res.status(200).send('ok');
}

// ✅ erro tratado explicitamente
function handleWebhook(req, res) {
  processWebhookAsync(req.body).catch((error) => {
    logger.error('Webhook failed', { body: req.body, error });
  });
  res.status(200).send('ok');
}
```

## 7. Violação de SRP 🟠
```typescript
// ❌ UserService com 5 responsabilidades
class UserService {
  async createUser(data) {
    // valida + hasha senha + salva no banco + envia email + registra analytics
  }
}

// ✅ responsabilidades separadas
class UserService {
  constructor(
    private readonly userRepository: IUserRepository,
    private readonly passwordHasher: IPasswordHasher,
    private readonly eventBus: IEventBus,
  ) {}

  async createUser(data: CreateUserDto): Promise<User> {
    UserValidator.validate(data);
    const hash = await this.passwordHasher.hash(data.password);
    const user = await this.userRepository.create({ ...data, password: hash });
    await this.eventBus.publish(new UserCreatedEvent(user)); // email e analytics são subscribers
    return user;
  }
}
```

## 8. Credencial Hardcodada 🚫
```typescript
// ❌
const stripe = new Stripe('sk_live_AbCdEf123...');

// ✅
const stripe = new Stripe(
  process.env.STRIPE_SECRET_KEY ?? (() => { throw new Error('STRIPE_SECRET_KEY not set') })()
);
```

## 9. Ausência de Paginação 🔴
```typescript
// ❌ retorna tudo — timeout e OOM com dados reais
app.get('/users', async (req, res) => {
  const users = await userRepo.findAll(); // pode ser 1 milhão
  res.json(users);
});

// ✅
app.get('/users', async (req, res) => {
  const page = Math.max(1, parseInt(req.query.page) || 1);
  const limit = Math.min(100, parseInt(req.query.limit) || 20);
  const [users, total] = await Promise.all([
    userRepo.findAll({ skip: (page - 1) * limit, take: limit }),
    userRepo.count(),
  ]);
  res.json({ data: users, pagination: { page, limit, total, hasNextPage: page * limit < total } });
});
```

## 10. Dependency Inversion Violation 🟠
```typescript
// ❌ acoplamento direto — impossível testar sem enviar email real
class UserService {
  private emailService = new EmailService(); // instanciação direta
}

// ✅ injeção de dependência
class UserService {
  constructor(private readonly emailService: IEmailService) {}
  // em testes: injetar MockEmailService
  // em produção: injetar EmailService real via DI container
}
```
