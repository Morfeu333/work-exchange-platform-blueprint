# Work Exchange Platform — Blueprint

Blueprint BMAD completo para construção de uma plataforma de work exchange / voluntariado em viagem, inspirada no [Worldpackers](https://www.worldpackers.com) (7.9M+ usuários, 140+ países).

> Gerado via análise profunda da plataforma + metodologia BMAD. Base para integração com RecrutaCIS.

## Estrutura do Vault

| Arquivo | Conteúdo |
|---------|----------|
| `00 - Home.md` | MOC — índice de navegação |
| `01 - Product Brief.md` | Visão, personas, modelo de negócio, KPIs |
| `02 - PRD.md` | 25 FRs, 10 NFRs, 8 Epics, ~70 stories |
| `03 - Sitemap e Rotas.md` | 100+ rotas, query params, tracking |
| `04 - User Flows.md` | 11 fluxos com diagramas Mermaid |
| `05 - Screen Specs.md` | 20 telas especificadas |
| `06 - Data Model.md` | 15+ tabelas SQL, ERD Mermaid, enums TypeScript |
| `07 - API Spec.md` | 50+ endpoints REST |
| `08 - Business Logic.md` | Double-blind reviews, WP Safeguard, algoritmos |
| `09 - Architecture.md` | Stack completa, monorepo, cache, escalabilidade |
| `10 - UI Components.md` | 25+ componentes React/Tailwind/shadcn |
| `Platform Overview.canvas` | Canvas visual interativo (abrir no Obsidian) |

## Stack Recomendada

**Frontend:** Next.js 14+ · TypeScript · Tailwind CSS · shadcn/ui · TanStack Query · Zustand

**Backend:** NestJS · Prisma ORM · PostgreSQL (Supabase) · Redis · BullMQ

**Infra:** Vercel · Cloudflare · Cloudinary · Stripe · Resend · Sentry · Posthog

## Como usar no Obsidian

1. Clone o repositório
2. `File → Open Vault → Selecionar a pasta clonada`
3. Abra `Platform Overview.canvas` para a visão geral interativa

## Plataforma Analisada

| Métrica | Valor |
|---------|-------|
| Usuários | 7.9M+ |
| Viagens confirmadas | 210k+ |
| Reviews | 470k+ |
| Países | 140+ |
| Rating médio | 4.8★ |
| Planos | $59–$219/ano |
| Tipos de host | 27+ |

---

*Gerado em 2026-06-18 via Claude Code + metodologia BMAD*
