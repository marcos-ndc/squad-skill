# Template do Relatório de Code Review

## Relatório completo

```markdown
# Code Review — [Nome da Feature / PR]

**Escopo**: [arquivo(s) revisado(s)]
**Stack**: [linguagem + framework]

---

## Resumo Executivo

[2-4 frases sobre o estado geral]

**Veredicto**: 🚫 REPROVADO / 🟠 APROVADO COM RESSALVAS / ✅ APROVADO

Bloqueadores para merge: [N]
Críticos a corrigir neste PR: [N]
Melhorias recomendadas: [N]

---

## D1 — Conformidade com a Spec

### ✅ Requisitos atendidos
- [critério] → implementado em [arquivo:linha]

### 🚫 Requisitos NÃO atendidos
- **[SEVERIDADE]**: [descrição]
  - Spec diz: "[trecho]"
  - Código faz: [o que foi implementado]
  - Correção: [o que fazer]

---

## D2 — Clean Code

**[SEVERIDADE] [Categoria]: [Título]**
- Onde: `arquivo.ts:42`
- Problema: [descrição]
- Impacto: [por que importa]
- Correção:
  ```typescript
  // ❌ Atual
  // ✅ Sugerido
  ```

---

## D3 — Clean Architecture

**[SEVERIDADE] [Princípio]: [Título]**
- Onde: `arquivo.ts:linha`
- Problema: [descrição]
- Correção: [código antes/depois]

---

## D4 — Bugs e Riscos

**[SEVERIDADE] [Categoria]: [Título]**
- Onde: `arquivo.ts:linha`
- Problema: [descrição]
- Cenário de falha: [quando quebra em produção]
- Impacto: [consequência]
- Correção: [código antes/depois]

---

## D5 — Segurança

**[SEVERIDADE] [Vulnerabilidade]: [Título]**
- Onde: `arquivo.ts:linha`
- Exploração: [como um atacante usa isso]
- Impacto: [o que pode ser comprometido]
- Correção: [código antes/depois]

---

## ✅ Boas Práticas Identificadas

- [prática] em [onde]: [por que é boa]

---

## Lista de Ações

| # | Severidade | Arquivo | Descrição | Ação |
|---|---|---|---|---|
| 1 | 🚫 | auth.ts:45 | SQL Injection | Usar prepared statement |
| 2 | 🔴 | order.ts:78 | Race condition | Adicionar transação |

---

## Perguntas para o Autor

1. [pergunta técnica ou de contexto]
```

---

## Versão resumida (PRs < 100 linhas)

```markdown
## Code Review — [PR]

**Veredicto**: ✅ / 🟠 / 🚫

🔴 **arquivo:linha** — problema + correção
🟠 **arquivo:linha** — sugestão
✅ [o que está bem feito]

**Antes do merge:**
- [ ] [item obrigatório]
```
