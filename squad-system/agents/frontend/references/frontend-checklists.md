# Checklists de Produção — Frontend

## Checklist pré-deploy

### Funcionalidade
- [ ] Todos os estados implementados: loading, error, empty, success
- [ ] Formulários: validação client-side + server-side errors mapeados
- [ ] Ações destrutivas têm confirmação
- [ ] Links internos funcionam (sem 404s)
- [ ] Redirecionamentos corretos (auth → login, etc.)

### Acessibilidade (WCAG 2.1 AA)
- [ ] axe DevTools: zero violações Critical e Serious
- [ ] Navegação por teclado: Tab, Shift+Tab, Enter, Esc funcionam
- [ ] Skip link presente ("Ir para conteúdo principal")
- [ ] Heading hierarchy sem pular níveis (h1 → h2 → h3)
- [ ] Todos os inputs têm label associado
- [ ] Todas as imagens têm alt (descritivo ou "" para decorativas)
- [ ] Modais: foco move para dentro, Esc fecha, foco retorna ao trigger
- [ ] Contraste: validado com WebAIM Contrast Checker
- [ ] ARIA roles: usados apenas quando HTML semântico não é suficiente

### Performance
- [ ] Lighthouse score ≥ 90 em Performance
- [ ] LCP < 2.5s (testar em conexão 4G simulada)
- [ ] CLS < 0.1 (imagens com dimensões, fontes com font-display: swap)
- [ ] Imagens: Next.js Image component, tamanhos corretos, WebP
- [ ] Fonts: preload das fontes críticas, subset quando possível
- [ ] Bundle: analisar com next/bundle-analyzer (sem deps desnecessárias)
- [ ] Código dividido por rota (automático no App Router)

### Segurança
- [ ] dangerouslySetInnerHTML: não existe OU usa DOMPurify
- [ ] Tokens de auth: httpOnly cookie (não localStorage)
- [ ] Dados sensíveis: não aparecem em URL ou console.log
- [ ] CSP headers: configurados no next.config.js
- [ ] Deps: npm audit sem CVEs críticos

### Responsividade
- [ ] Testado em 375px (iPhone SE), 768px (tablet), 1280px (desktop)
- [ ] Texto legível sem zoom em mobile (mínimo 16px)
- [ ] Touch targets ≥ 44x44px em elementos clicáveis
- [ ] Tabelas: scroll horizontal em mobile (não quebrar layout)
- [ ] Modais: full-screen em mobile

---

## Checklist de novo componente

Antes de fazer PR de um componente:

```
Design:
  [ ] Tokens usados (não valores hardcoded)
  [ ] Todos os estados do Figma implementados
  [ ] Responsivo conforme especificação

Props:
  [ ] Interface TypeScript completa e documentada
  [ ] Valores default fazem sentido
  [ ] Props de estilo: className (não style inline)
  [ ] Ref forwarding se for elemento HTML interativo

Acessibilidade:
  [ ] Role semântico correto
  [ ] aria-label quando não há texto visível
  [ ] Keyboard navigation funciona
  [ ] Contraste verificado

Testes:
  [ ] Renderiza sem erro
  [ ] Estados: loading, error, empty testados
  [ ] Interações: click, keyboard events
  [ ] Acessibilidade: axe no teste

Storybook (se aplicável):
  [ ] Story para cada variante
  [ ] Story para cada estado
  [ ] Controls configurados
```

---

## Configuração next.config.js de referência

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Strict mode: detecta efeitos colaterais e deprecations
  reactStrictMode: true,

  // Imagens: domínios permitidos
  images: {
    domains: ['cdn.suaempresa.com', 'storage.googleapis.com'],
    formats: ['image/avif', 'image/webp'],
  },

  // Headers de segurança
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          { key: 'X-Frame-Options', value: 'DENY' },
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
          { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
        ],
      },
    ]
  },

  // Redirects
  async redirects() {
    return [
      { source: '/home', destination: '/', permanent: true },
    ]
  },
}

module.exports = nextConfig
```

---

## Configuração Tailwind de referência (com tokens)

```javascript
// tailwind.config.ts
import type { Config } from 'tailwindcss'
import { tokens } from './src/tokens'

export default {
  content: ['./src/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        // Mapeando tokens semânticos como classes Tailwind
        'action-primary':         tokens.color.semantic['action-primary'],
        'action-primary-hover':   tokens.color.semantic['action-primary-hover'],
        'feedback-error':         tokens.color.semantic['feedback-error'],
        'feedback-error-bg':      tokens.color.semantic['feedback-error-bg'],
        'surface-base':           tokens.color.semantic['surface-base'],
        'surface-raised':         tokens.color.semantic['surface-raised'],
        'text-primary':           tokens.color.semantic['text-primary'],
        'text-secondary':         tokens.color.semantic['text-secondary'],
        'border-default':         tokens.color.semantic['border-default'],
        // ... resto dos tokens
      },
      fontFamily: {
        sans: tokens.typography.fontFamily.sans.split(','),
        mono: tokens.typography.fontFamily.mono.split(','),
      },
      borderRadius: tokens.radius,
      boxShadow: tokens.shadow,
    },
  },
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
  ],
} satisfies Config
```
