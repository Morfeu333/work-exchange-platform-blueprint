---
title: Work Exchange Platform — Home
tags:
  - platform/overview
  - bmad/index
aliases:
  - Home
  - MOC
  - Index
date: 2026-06-18
status: complete
---

# 🌐 Work Exchange Platform

> [!abstract] O que é esta documentação?
> Blueprint completo para construir uma plataforma de **work exchange / voluntariado em viagem** inspirada no Worldpackers.com. Gerada por análise exaustiva da plataforma original — 15+ páginas raspadas, 162KB de documentação estruturada.

## Mapa de Documentos

```mermaid
graph LR
    A[🏠 Home] --> B[01 Product Brief]
    A --> C[02 PRD]
    A --> D[03 Sitemap]
    A --> E[04 User Flows]
    A --> F[05 Screen Specs]
    A --> G[06 Data Model]
    A --> H[07 API Spec]
    A --> I[08 Business Logic]
    A --> J[09 Architecture]
    A --> K[10 UI Components]
```

## Navegação Rápida

| # | Doc | Conteúdo | Status |
|---|-----|----------|--------|
| 01 | [[01 - Product Brief]] | Visão, modelo de negócio, personas, planos | ✅ |
| 02 | [[02 - PRD]] | 25 FRs · 10 NFRs · 8 Epics · ~70 stories | ✅ |
| 03 | [[03 - Sitemap e Rotas]] | 100+ rotas · query params · tracking | ✅ |
| 04 | [[04 - User Flows]] | 11 fluxos completos · matriz de acesso | ✅ |
| 05 | [[05 - Screen Specs]] | 20 telas especificadas com componentes | ✅ |
| 06 | [[06 - Data Model]] | DDL SQL · 15+ tabelas · índices · enums | ✅ |
| 07 | [[07 - API Spec]] | 50+ endpoints REST com req/res | ✅ |
| 08 | [[08 - Business Logic]] | Double-blind · Safeguard · algoritmos | ✅ |
| 09 | [[09 - Architecture]] | Stack · infra · cache · escalabilidade | ✅ |
| 10 | [[10 - UI Components]] | 25+ componentes · design tokens | ✅ |

> [!tip] Canvas Visual
> Abra o [[Platform Overview]] para ver o mapa visual completo da plataforma em canvas interativo.

---

## Conceito em 30 Segundos

> [!note] O Modelo
> **Viajantes** pagam plano anual ($59–$159) e podem se hospedar gratuitamente em troca de colaboração.  
> **Hosts** (hostels, fazendas, ONGs, projetos eco) listam vagas gratuitamente e recebem ajuda operacional.  
> **Plataforma** monetiza exclusivamente pelo lado do viajante.

### Números de Referência (Worldpackers)
- **7.9M+** usuários · **210k+** viagens · **470k+** reviews · **140+** países
- **4.8★** rating médio · **97%** membros com 3 apps recebem resposta · **$20k/ano** para projetos

---

## Tipos de Hosts (27+)

#host/hostel #host/farm #host/ngo #host/eco-village #host/homestay #host/camping #host/coliving #host/surf-camp #host/boat

Hostel · Farm · NGO · Eco Village · Homestay · Guest House · Permacultura · Eco Lodge · Camping · Sustainable Community · Holistic Center · School · Pousada · Animal Shelter · Shared Home · Coliving · Surf Camp · Boat · Winery · Yoga Studio · Community · Social Project · Non-profit Project

---

## Planos

| Plano | Preço | Safeguard | Priority Support | Academy |
|-------|-------|-----------|-----------------|---------|
| Solo Trips | $59 | $59 | ✗ | Track 1 |
| Solo Pack | $109 | $199 | ✗ | Tracks 1+2 |
| Solo Pack Plus | $159 | $399 | ✓ | Todos |
| Partners Trips | $89 | $59 | ✗ | Track 1 |
| Partners Pack | $149 | $199 | ✗ | Tracks 1+2 |
| Partners Pack Plus | $219 | $399 | ✓ | Todos |

---

## Stack Técnica

> [!example] Recomendação
> **Frontend:** Next.js 14+ · TypeScript · Tailwind · shadcn/ui  
> **Backend:** NestJS · Prisma ORM · PostgreSQL · Redis  
> **Infra:** Vercel · Supabase · Cloudflare · Cloudinary · Stripe

Ver detalhes completos em [[09 - Architecture]].

---

*Documentação gerada em 2026-06-18 por análise do Worldpackers.com via Firecrawl + análise manual de 15+ páginas.*
