# UX Patterns Reference

Biblioteca de padrões UX para uso nos projetos da N&DC.
Cada padrão indica quando usar, quando NÃO usar, e implementação.

---

## Padrões de Navegação

### Sidebar Navigation (B2B)
**Quando usar**: 5+ seções principais, usuário experiente, desktop-first
**Quando NÃO usar**: apps mobile-first, menos de 4 seções, usuário ocasional

```
Anatomia:
  [Logo]
  [Search global]           ← sempre visível em apps complexos
  ─────────────────
  [Nav item ativo]          ← estado ativo claro (cor + indicador)
  [Nav item]
  [Nav item com submenu ▾]
  ─────────────────
  [Seção secundária]
  ─────────────────
  [Usuário + Avatar]        ← sempre no bottom
  [Configurações]
  [Logout]

Comportamento:
  - Colapsável (apenas ícones) para ganhar espaço
  - Estado persistido no localStorage
  - Keyboard: Tab navega, Enter expande submenus
```

### Tab Navigation (seções relacionadas)
**Quando usar**: 2-6 seções do mesmo contexto, conteúdo comparável
**Quando NÃO usar**: mais de 7 tabs (usar sidebar), conteúdo muito diferente

```
Regras:
  - Label: substantivo curto (não verbo)
  - Indicador ativo: linha embaixo OU background
  - Badge de contagem: apenas para notificações relevantes
  - Mobile: scroll horizontal, não dropdown de tabs
  - URL: cada tab deve ter URL própria (browser back funciona)
```

---

## Padrões de Dados

### Data Table (B2B essencial)
**Anatomia completa**:
```
[Título da tabela]    [Filtros rápidos]    [Search]    [+ Novo]
─────────────────────────────────────────────────────────────────
[ ] | Campo 1 ↑↓ | Campo 2 ↑↓ | Campo 3    | Ações
─────────────────────────────────────────────────────────────────
[x] | Valor      | Valor      | Valor      | [Editar] [⋮]
[ ] | Valor      | Valor      | Valor      | [Editar] [⋮]
─────────────────────────────────────────────────────────────────
Mostrando 1-20 de 347   [< 1 2 3 ... 18 >]   [20 por página ▾]
```

**Comportamentos obrigatórios**:
- Sort: click no header, indicador visual de direção
- Seleção: checkbox na linha + checkbox "selecionar todos"
- Ações em bulk: aparecem apenas quando itens selecionados
- Coluna de ações: sempre à direita, não sortável
- Estado vazio: com ação (não só "sem dados")
- Loading: skeleton das linhas (não spinner no centro)
- Erro: mensagem com botão de retry

### Empty States
**Anatomia**:
```
[Ícone ilustrativo — não genérico]
[Título: o que não existe]
[Descrição: por que e o que fazer]
[CTA primário: ação para resolver]
[Link secundário: saiba mais] ← opcional
```

**Variações por contexto**:
```
Primeira vez:
  "Nenhum pedido ainda"
  "Quando você criar seu primeiro pedido, ele aparecerá aqui."
  [Criar pedido]

Filtro ativo sem resultado:
  "Nenhum resultado para esses filtros"
  "Tente remover alguns filtros para ver mais resultados."
  [Limpar filtros]

Erro de permissão:
  "Você não tem acesso a esta seção"
  "Fale com o administrador para solicitar acesso."
  [Voltar]

Erro de carregamento:
  "Não conseguimos carregar os dados"
  "Verifique sua conexão e tente novamente."
  [Tentar novamente]
```

---

## Padrões de Formulário

### Progressive Disclosure em formulários
**Quando usar**: formulários > 5 campos, dados condicionais

```
Step 1: Informações básicas (sempre visíveis)
  → usuário completa
Step 2: Detalhes (aparece após Step 1 válido)
  → campos que dependem do passo anterior
Step 3: Confirmação (revisar antes de enviar)
  → resumo + checkbox de confirmação para ações irreversíveis
```

### Validação — timing correto
```
onBlur (ao sair do campo):
  → validações de formato (email, CPF, data)
  → NÃO validar enquanto digita (frustrante)

onSubmit:
  → validações que precisam de contexto completo
  → validações de servidor (email já cadastrado)

Após erro de servidor:
  → re-validar no campo específico que causou erro
  → manter foco no primeiro campo com erro

Mensagens de erro:
  ❌ "Campo inválido"
  ❌ "Erro de validação"
  ✅ "Informe um email válido (ex: nome@empresa.com)"
  ✅ "A senha deve ter pelo menos 8 caracteres"
```

### Confirmação de ação destrutiva
```
Baixo risco (desfazível): toast com undo
  "Item removido — Desfazer"

Médio risco (difícil desfazer): confirm dialog
  "Cancelar pedido #123?"
  "Esta ação não pode ser desfeita. O estoque será restaurado."
  [Cancelar] [Confirmar cancelamento]

Alto risco (irreversível): digitação de confirmação
  "Para deletar sua conta, digite seu email abaixo:"
  [_____________________]
  [Cancelar] [Deletar minha conta]
```

---

## Padrões de Feedback

### Toast Notifications
```
Posição: top-right (desktop) / bottom (mobile)
Duração:
  Sucesso:    3s (auto-dismiss)
  Info:       4s
  Warning:    6s (não auto-dismiss se ação necessária)
  Erro:       não auto-dismiss (usuário deve ver e agir)

Anatomia:
  [Ícone] [Mensagem principal]           [✕]
          [Ação opcional — "Desfazer"]

Máximo simultâneo: 3 toasts empilhados
Overflow: os mais antigos saem primeiro
```

### Loading States
```
< 300ms:      não mostrar loader (flash incomoda)
300ms - 1s:   spinner inline (sem bloquear UI)
1s - 3s:      skeleton screen (mesma estrutura do conteúdo)
> 3s:         skeleton + mensagem de progresso ("Processando...")
> 10s:        permitir cancelar + estimativa de tempo

Skeleton rules:
  - Mesma estrutura do conteúdo real (não retângulos genéricos)
  - Animação sutil (shimmer, não pulsação forte)
  - Não usar spinner no centro da tela para conteúdo de lista
```

---

## Padrões Responsivos

### Mobile-First vs Desktop-First
```
Quando usar Mobile-First:
  → Produto B2C (maioria acessa por celular)
  → PWA / app web
  → > 50% do tráfego mobile (confirmar com analytics)

Quando usar Desktop-First (e adaptar para mobile):
  → Dashboard B2B (usuário trabalha no computador)
  → Admin panels, CMS, ferramentas internas
  → Tabelas complexas, formulários extensos

Breakpoints para decisão:
  sm (640px):  smartphone landscape
  md (768px):  tablet portrait
  lg (1024px): tablet landscape / laptop pequeno
  xl (1280px): desktop padrão
  2xl (1536px): telas largas
```

### Padrão de grid responsivo
```css
/* Container padrão */
.container {
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 1rem;        /* mobile */
}

@media (min-width: 768px) {
  .container { padding: 0 1.5rem; }
}

@media (min-width: 1024px) {
  .container { padding: 0 2rem; }
}

/* Grid de conteúdo */
.content-grid {
  display: grid;
  grid-template-columns: 1fr;                    /* mobile: 1 coluna */
  gap: 1rem;
}

@media (min-width: 768px) {
  .content-grid {
    grid-template-columns: repeat(2, 1fr);        /* tablet: 2 colunas */
  }
}

@media (min-width: 1024px) {
  .content-grid {
    grid-template-columns: repeat(3, 1fr);        /* desktop: 3 colunas */
  }
}
```
