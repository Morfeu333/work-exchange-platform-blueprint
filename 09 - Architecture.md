---
title: Architecture — Stack Técnica
tags:
  - bmad/architecture
  - tech/nextjs
  - tech/postgresql
  - tech/supabase
aliases:
  - Architecture
  - Stack
  - Arquitetura
date: 2026-06-18
status: complete
related:
  - "[[06 - Data Model]]"
  - "[[07 - API Spec]]"
  - "[[10 - UI Components]]"
---

# 09 — Architecture

> [!abstract] Next.js 14+ · NestJS · PostgreSQL (Supabase) · Redis · Vercel · Stripe

## Visão Geral

```mermaid
graph TB
    subgraph Clientes
        WEB[Next.js SSR/CSR]
        PWA[PWA Mobile]
    end

    subgraph Edge
        CF[Cloudflare CDN\nDDoS · Cache · Image]
        VE[Vercel Edge\nGeolocalização · A/B]
    end

    subgraph API
        GW[API Gateway\nRate Limiting · Auth]
        API[NestJS REST API]
        WH[Stripe Webhook]
        UP[Cloudinary Upload]
    end

    subgraph Data
        PG[(PostgreSQL\nSupabase)]
        RD[(Redis\nCache + Queue)]
        BQ[BullMQ Workers\nEmails + Crons]
    end

    subgraph External
        ST[Stripe\nPagamentos]
        SG[Resend\nEmails]
        CL[Cloudinary\nImagens]
        MB[Mapbox\nMapas]
        SE[Sentry\nMonitoring]
        PH[Posthog\nAnalytics]
    end

    WEB & PWA --> CF --> VE --> GW --> API
    API --> PG & RD
    RD --> BQ --> SG
    WH --> API
    UP --> CL
    API --> ST & CL & MB
    API --> SE & PH
```

---

## Stack Detalhada

### Frontend

| Tecnologia | Versão | Motivo |
|-----------|--------|--------|
| **Next.js** | 14+ App Router | SSR para SEO · RSC para performance |
| **TypeScript** | 5+ | Type safety end-to-end |
| **Tailwind CSS** | 3+ | Estilização rápida e consistente |
| **shadcn/ui** | latest | Componentes acessíveis (Radix UI) |
| **TanStack Query** | 5+ | Cache client · loading states |
| **Zustand** | 4+ | Estado global leve |
| **react-hook-form + zod** | latest | Forms type-safe |
| **Mapbox GL JS** | 3+ | Mapas nas posições |
| **Framer Motion** | 11+ | Animações (hero, counters) |

### Backend

| Tecnologia | Motivo |
|-----------|--------|
| **Node.js + NestJS** | Framework opinado · DI · módulos |
| **Prisma ORM** | Type-safe queries · migrations |
| **PostgreSQL** | ACID · JSONB · full-text search nativo |
| **Supabase** | PG gerenciado · auth helpers · storage |
| **Redis** | Cache · sessões · rate limiting · queues |
| **BullMQ** | Background jobs (emails, crons, safeguard) |

### Infraestrutura

| Serviço | Uso |
|---------|-----|
| **Vercel** | Deploy Next.js + API routes serverless |
| **Supabase** | PostgreSQL + Storage + Auth |
| **Cloudflare** | CDN · DDoS · DNS · image resizing |
| **Cloudinary** | Upload · otimização · CDN de imagens |
| **Stripe** | Pagamentos |
| **Resend** | Emails transacionais (+ React Email) |
| **Sentry** | Error tracking + performance |
| **Posthog** | Analytics de produto |

---

## Estrutura do Monorepo

```
/
├── apps/
│   ├── web/                    # Next.js 14+ App Router
│   │   ├── app/
│   │   │   ├── (public)/       # Homepage, search, positions, plans
│   │   │   ├── (auth)/         # sign_up, sign_in
│   │   │   ├── (dashboard)/    # Área viajante
│   │   │   └── (host)/         # Área host
│   │   ├── components/
│   │   │   ├── ui/             # shadcn components
│   │   │   ├── layout/         # Navbar, Footer
│   │   │   ├── position/       # PositionCard, PositionDetail
│   │   │   └── search/         # SearchFilters, SearchResults
│   │   └── lib/                # utils, api client, formatters
│   │
│   └── api/                    # NestJS
│       └── src/
│           ├── auth/           # JWT, OAuth, guards
│           ├── users/
│           ├── hosts/
│           ├── positions/
│           ├── applications/
│           ├── trips/
│           ├── reviews/
│           ├── payments/       # Stripe integration
│           ├── messages/
│           ├── academy/
│           └── notifications/  # BullMQ jobs
│
└── packages/
    ├── types/                  # Shared TypeScript types
    └── config/                 # eslint, tsconfig shared
```

---

## Estratégia de Cache

| Dado | TTL | Estratégia |
|------|-----|-----------|
| Homepage HTML | 5 min | CDN + ISR |
| Página de posição | 10 min | CDN + ISR |
| Resultados de busca | 2 min | Redis |
| Perfil de host | 15 min | Redis |
| Lista de planos | 1h | Redis |
| Dados do usuário logado | — | Direct DB (sem cache) |
| Reviews de posição | 5 min | Redis |

### ISR (Incremental Static Regeneration)

```typescript
// app/positions/[id]/page.tsx
export const revalidate = 600  // 10 min

export async function generateStaticParams() {
  // Pre-gerar top 1000 posições mais populares
  const top = await db.positions.findMany({
    orderBy: { total_reviews: 'desc' }, take: 1000
  })
  return top.map(p => ({ id: String(p.id) }))
}
```

---

## Autenticação

```
Login → Backend gera:
  access_token (24h) + refresh_token (30 dias)
  → Ambos em httpOnly cookies (NUNCA localStorage)

Request autenticado:
  1. Middleware valida JWT
  2. Expirado → tenta refresh via cookie
  3. Refresh inválido → 401 → redirect /sign_in
```

---

## Search

```sql
-- Full-text search com tsvector
ALTER TABLE positions ADD COLUMN search_vector tsvector;

-- Trigger para manter atualizado
CREATE TRIGGER positions_search_update
BEFORE INSERT OR UPDATE ON positions
FOR EACH ROW EXECUTE FUNCTION update_position_search_vector();

CREATE INDEX idx_positions_search ON positions USING GIN(search_vector);

-- Busca com relevância
SELECT p.*, ts_rank(p.search_vector, query) as rank
FROM positions p, to_tsquery('english', :terms) query
WHERE p.search_vector @@ query
ORDER BY rank DESC;
```

> [!tip] Escalabilidade de Search
> Para volume > 1M posições: migrar para **Meilisearch** ou **Typesense** sem mudar a API pública.

---

## Escalabilidade por Fase

| Fase | Usuários | Infra |
|------|----------|-------|
| MVP | 0–10k | Vercel + Supabase Free + Redis Cloud free |
| Crescimento | 10k–100k | Supabase Pro + PgBouncer + Redis dedicado + Workers em Railway |
| Escala | 100k+ | Read replicas PG + Meilisearch + Cloudflare Stream |

---

*← [[08 - Business Logic]] · → [[10 - UI Components]]*
