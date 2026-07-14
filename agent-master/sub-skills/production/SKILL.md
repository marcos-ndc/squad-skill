---
name: production
description: Agentes de IA em produção — deploy containerizado, observabilidade, segurança, guardrails e checklist pré-deploy.
---

# Sub-skill: Agentes em Produção

> Carregada automaticamente pela skill mestra `agent-master` quando o pedido envolve deploy, monitoramento, segurança ou escalabilidade de agentes.

## Escopo

Deploy, observabilidade, segurança e escalabilidade de agentes de IA em ambiente real. Inclui plataformas de deploy, ferramentas de observabilidade, guardrails de segurança e checklist pré-deploy.

## Tabela de decisão de plataforma

```
MVP / startup / simplicidade   → Railway (Docker + GitHub Actions, custo baixo)
Controle máximo / self-hosted  → VPS com Traefik (Hostinger, DigitalOcean)
Enterprise / auto-scaling      → Azure Container Apps
```

## Arquivos de referência

- `refs/deploy.md` — Docker, Railway, VPS com Traefik, Azure Container Apps
- `refs/observability.md` — LangSmith, Langfuse, Helicone, configuração de alertas
- `refs/security.md` — prompt injection, PII masking, output validation, circuit breaker
- `refs/checklist-prod.md` — **carregar sempre ao final**: checklist 20+ itens pré-deploy

## Como agir

1. Identifique a plataforma de deploy pelo perfil do usuário (MVP vs enterprise)
2. Carregue os refs relevantes ao foco do pedido
3. **Sempre termine com `refs/checklist-prod.md`** — nenhum agente vai a produção sem o checklist
4. Versões pinadas com nota de "verificar versão mais recente"
5. Siga o template de output da skill mestra: diagnóstico → arquitetura → código → pontos de atenção
