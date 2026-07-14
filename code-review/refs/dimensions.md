# As 5 Dimensões do Code Review

## D1 — Conformidade com a Especificação

> "O código faz o que foi pedido? Faz apenas o que foi pedido?"

```
Requisitos funcionais
  □ Cada critério de aceite foi implementado?
  □ Há critérios não implementados?
  □ Há comportamento fora da spec? (scope creep)
  □ Casos de borda da spec foram tratados?
  □ Fluxos de erro da spec foram implementados?

Contratos de API
  □ Endpoints têm exatamente os campos definidos na spec?
  □ Status codes correspondem ao contrato?
  □ Schema de request/response está correto?

Regras de negócio
  □ Validações de negócio estão corretas?
  □ Cálculos implementam a fórmula correta?
  □ Condições (se/então) foram implementadas?
```

---

## D2 — Clean Code

### Nomenclatura
```
❌ Nomes genéricos: data, info, temp, aux, result, flag
❌ Abreviações crípticas: usrMgr, calcTtl, getProdByCtg
❌ Nomes enganosos: getUserList() que retorna 1 usuário
❌ Inconsistência: getUser() e fetchOrder() e retrieveProduct()

✅ Nomes que revelam intenção: calculateMonthlyInterest()
✅ Booleanos: isEligible, hasPermission, canDelete
✅ Funções com verbos: processPayment(), validateInput()

□ Variáveis e funções têm nomes que revelam intenção?
□ Funções têm nomes de verbos descritivos?
□ Constantes mágicas foram nomeadas?
```

### Funções
```
❌ Função com mais de 20 linhas (múltiplas responsabilidades)
❌ Mais de 3 parâmetros (use objeto de configuração)
❌ Flag parameters: processUser(user, true, false)
❌ Side effects ocultos: getUser() que também envia email

□ Cada função faz uma e apenas uma coisa?
□ Máximo 3 parâmetros?
□ Side effects explícitos no nome?
□ Sem flag parameters?
```

### Comentários
```
❌ Comentários que repetem o código: // incrementa i \n i++
❌ Comentários desatualizados (mentem)
❌ Código comentado sem explicação
❌ TODOs sem owner: // TODO: fix later

✅ Comentários explicam o PORQUÊ
✅ Docstrings em APIs públicas e funções complexas
```

---

## D3 — Clean Architecture

### Princípios SOLID
```
S — Single Responsibility
  □ Cada classe tem apenas uma razão para mudar?
  □ Services não acumulam responsabilidades de repo, notificação, etc.?

O — Open/Closed
  □ Novas funcionalidades adicionadas sem modificar código existente?

L — Liskov Substitution
  □ Subclasses podem substituir a base sem quebrar o sistema?

I — Interface Segregation
  □ Interfaces são coesas? (sem métodos não utilizados)

D — Dependency Inversion
  □ Dependências são injetadas, não instanciadas internamente?
  □ new ConcreteService() dentro de classe de negócio → 🔴
```

### Separação de camadas
```
□ Lógica de negócio isolada de frameworks e infraestrutura?
□ Repositórios conhecem HTTP/controller? → 🔴
□ Controllers contêm regras de negócio? → 🔴
□ Entidades importam ORM ou banco? → 🔴
□ Circular dependencies? → 🔴
□ God class (+500 linhas, muitas responsabilidades)? → 🔴
```

---

## D4 — Bugs e Riscos em Produção

### Erros e exceções
```
🚫 catch (e) {} — silencia erros sem log
🚫 Retorno de null sem documentação
🔴 Ausência de validação de inputs externos
🔴 Stack trace exposto em resposta de API

□ Todos os caminhos de erro tratados?
□ Exceções têm contexto para debugging?
□ Erros de infraestrutura têm retry ou fallback?
□ Respostas de erro não vazam detalhes internos?
```

### Concorrência e performance
```
🔴 Check-then-act sem atomicidade (race condition)
🔴 N+1 queries em loop
🔴 Query sem índice em tabela grande
🟠 Carregamento de tabela inteira em memória
🟠 Ausência de paginação em endpoints de listagem
🟠 Timeout não configurado em chamadas HTTP externas
🟠 Floating promises sem .catch()
```

### Testes
```
🔴 Código crítico de negócio sem nenhum teste
🔴 Assertions sempre verdadeiras (testes que não testam)
🟠 Sem cobertura de caminhos de erro
🟠 Testes com dependência de ordem de execução
```

---

## D5 — Segurança

### Injeção e validação
```
🚫 SQL Injection: query com concatenação de string
🚫 Command Injection: exec() com input do usuário
🚫 XSS: HTML renderizado sem escape
🔴 Input do usuário sem validação ou sanitização
🔴 Deserialização sem validação de schema

□ Queries SQL com prepared statements?
□ Inputs validados (tipo, tamanho, formato)?
□ Outputs escapados antes de renderizar HTML?
```

### Autenticação e autorização
```
🚫 Endpoints protegidos acessíveis sem autenticação
🚫 IDOR: ID do recurso vem do usuário sem verificar ownership
🔴 JWT sem validação de expiração ou assinatura
🔴 Senhas em texto plano ou hash fraco (MD5, SHA1)
🔴 Operação administrativa sem verificação de role

□ Cada endpoint verifica autenticação?
□ Cada operação verifica ownership do recurso?
□ Senhas com bcrypt/Argon2 (custo ≥ 12)?
```

### Dados sensíveis
```
🚫 Credenciais hardcodadas (API keys, passwords, tokens)
🔴 PII ou dados sensíveis em logs
🔴 Stack traces retornados ao cliente
🟠 Dados sensíveis em query params de URL

□ Nenhuma credencial no código?
□ Logs sem senhas, tokens, CPF, cartão?
□ Respostas sem campos além do necessário?
```
