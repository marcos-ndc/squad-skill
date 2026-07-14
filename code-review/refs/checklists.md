# Checklists por Linguagem

## TypeScript / Node.js
```
Tipagem
  □ Sem uso de `any` — use `unknown` + type guards
  □ Funções têm tipos de retorno explícitos
  □ Nullable explícito: T | null | undefined

Async/Await
  □ Sem floating promises: someAsync() sem await/catch
  □ Promise.all() para operações paralelas (não await em loop)
  □ try/catch em todos os pontos de entrada async

Segurança
  □ Inputs validados com zod, joi ou class-validator
  □ Sem eval(), new Function(), innerHTML com dados do usuário
  □ Sem process.env direto — use configuração centralizada

NestJS
  □ DTOs com decorators de validação
  □ Guards para autenticação/autorização
  □ Exception filters para padronizar erros
```

## Python
```
Tipagem
  □ Type hints em todas as funções
  □ Pydantic ou dataclasses para modelos (não dicts soltos)

Exceções
  □ except específico (não except Exception genérico)
  □ Sem except: pass
  □ Contexto em exceções: raise X() from e

Performance
  □ select_related/prefetch_related para evitar N+1 (Django)
  □ Generators para grandes volumes

FastAPI
  □ Pydantic models para request/response
  □ Dependency injection para services
  □ Response models explícitos
```

## SQL / Banco de Dados
```
Segurança
  □ Prepared statements em todas as queries dinâmicas
  □ Sem concatenação de strings em SQL

Performance
  □ Índices para colunas em WHERE, JOIN, ORDER BY frequentes
  □ EXPLAIN em queries em tabelas > 10k registros
  □ Sem SELECT * em produção
  □ LIMIT em todas as queries de listagem

Migrations
  □ Backward compatible (sem downtime)
  □ Sem DROP COLUMN direto
  □ Data migration separada de schema migration
```

## React / Frontend
```
Performance
  □ useCallback/useMemo onde há risco real de re-render
  □ Listas com key estável (não index se reordena)
  □ Lazy loading para componentes pesados

Estado
  □ Server state com React Query/TanStack (não useState + useEffect)
  □ Sem useEffect para transformar dados

Acessibilidade
  □ Imagens com alt descritivo
  □ Botões com texto ou aria-label
  □ Labels associadas a inputs (htmlFor + id)
  □ Contraste ≥ 4.5:1 para texto normal

Segurança
  □ Sem dangerouslySetInnerHTML com dados do usuário
  □ Sem dados sensíveis em localStorage
```

## APIs REST
```
Design
  □ Verbos HTTP corretos: GET/POST/PUT/PATCH/DELETE
  □ Status codes semânticos: 200/201/204/400/401/403/404/422/500
  □ Paginação com: data[], total, page, limit, hasNextPage

Segurança
  □ Rate limiting implementado
  □ CORS com origens específicas (não *)
  □ Autenticação verificada antes de qualquer operação
  □ Autorização: usuário tem acesso a ESTE recurso específico
```
