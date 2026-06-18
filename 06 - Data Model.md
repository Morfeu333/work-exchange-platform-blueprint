---
title: Data Model — Schema do Banco
tags:
  - bmad/data-model
  - platform/database
  - tech/postgresql
aliases:
  - Data Model
  - Schema
  - Database
date: 2026-06-18
status: complete
related:
  - "[[07 - API Spec]]"
  - "[[08 - Business Logic]]"
  - "[[09 - Architecture]]"
---

# 06 — Data Model

> [!abstract] PostgreSQL (Supabase) · 15+ tabelas · DDL completo em `/Users/lucasautomatrix/docs/06-data-model.md`

## Diagrama de Entidades

```mermaid
erDiagram
    USERS ||--o{ MEMBERSHIPS : "tem"
    USERS ||--o{ APPLICATIONS : "envia"
    USERS ||--o{ REVIEWS : "escreve"
    USERS ||--o{ USER_BADGES : "ganha"
    USERS ||--o{ WISHLIST_ITEMS : "salva"

    HOSTS ||--o{ POSITIONS : "tem"
    HOSTS ||--o{ HOST_PHOTOS : "tem"
    HOSTS }o--|| USERS : "gerenciado por"

    POSITIONS ||--o{ APPLICATIONS : "recebe"
    POSITIONS ||--o{ POSITION_PHOTOS : "tem"

    APPLICATIONS ||--o{ TRIPS : "gera"
    TRIPS ||--o{ REVIEWS : "origina"
    TRIPS }o--|| POSITIONS : "em"
    TRIPS }o--|| HOSTS : "em"

    CONVERSATIONS ||--o{ MESSAGES : "tem"

    ACADEMY_TRACKS ||--o{ ACADEMY_COURSES : "contém"
    ACADEMY_COURSES ||--o{ ACADEMY_LESSONS : "tem"
    USERS ||--o{ ACADEMY_PROGRESS : "completa"
```

---

## Entidades Principais

### `users`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | BIGSERIAL PK | |
| `email` | VARCHAR UNIQUE | |
| `first_name`, `last_name` | VARCHAR | |
| `slug` | VARCHAR UNIQUE | URL pública |
| `nationality` | VARCHAR | ISO 3166 |
| `date_of_birth` | DATE | Mínimo 18 anos |
| `bio` | TEXT | |
| `languages` | JSONB | `[{language, level}]` |
| `skills_offered` | TEXT[] | Skills disponíveis |
| `role` | VARCHAR | `traveler | host | admin` |
| `is_verified_member` | BOOLEAN | Tem plano ativo |
| `profile_completion` | INTEGER | 0–100% |
| `facebook_uid`, `google_uid` | VARCHAR | OAuth |

### `memberships`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `plan_slug` | VARCHAR | `solo | extended_insurance_bundle | solo_bundle_plus | partners | ...` |
| `price_paid` | DECIMAL | |
| `valid_from`, `valid_until` | TIMESTAMP | |
| `safeguard_limit_usd` | DECIMAL | 59 / 199 / 399 |
| `has_priority_support` | BOOLEAN | |
| `academy_tracks` | TEXT[] | Tracks incluídos |
| `stripe_payment_intent_id` | VARCHAR | |
| `payment_status` | VARCHAR | `pending | completed | refunded` |
| `is_couple_plan` | BOOLEAN | |
| `partner_user_id` | BIGINT FK | 2ª pessoa |

### `hosts`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `type` | VARCHAR | 27+ tipos |
| `country_code`, `city` | VARCHAR | |
| `latitude`, `longitude` | DECIMAL | |
| `location_categories` | TEXT[] | beach, mountain, farm... |
| `sdg_goals` | INTEGER[] | 1–17 |
| `verification_status` | VARCHAR | `pending | verified | rejected` |
| `is_top_host` | BOOLEAN | Calculado por cron |
| `response_rate` | DECIMAL | % em 90 dias |
| `response_time_hours` | DECIMAL | Média em 90 dias |

### `positions`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `program_type` | VARCHAR | `work_exchange | social_impact | eco` |
| `skills_required` | TEXT[] | 12 skills |
| `hours_per_week` | INTEGER | |
| `days_off_per_week` | INTEGER | Default 2 |
| `accommodation_type` | VARCHAR | `team_dorm | shared_dorm | private_room | tent | ...` |
| `meals_included` | TEXT[] | `breakfast | lunch | dinner` |
| `extras` | TEXT[] | `fast_internet | laundry | kitchen | ...` |
| `min_stay_days`, `max_stay_days` | INTEGER | |
| `available_months` | INTEGER[] | 1–12 |
| `accepts_couples` | BOOLEAN | |
| `min_age`, `max_age` | INTEGER | |
| `endorsements` | TEXT[] | Propósitos |
| `sdg_goals` | INTEGER[] | |
| `higher_acceptance_chance` | BOOLEAN | Calculado |
| `is_top_host_position` | BOOLEAN | Herda do host |

### `applications`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `status` | VARCHAR | `pending → pre_approved → confirmed → completed | declined | cancelled_*` |
| `message` | TEXT | Carta de apresentação |
| `proposed_start_date` | DATE | |
| `agreed_*` | Vários | Campos do acordo formal |
| `formal_agreement_at` | TIMESTAMP | |

### `trips`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `status` | VARCHAR | `upcoming | active | completed | cancelled` |
| `safeguard_claimed` | BOOLEAN | |
| `traveler_reviewed_at` | TIMESTAMP | |
| `host_reviewed_at` | TIMESTAMP | |
| `reviews_visible_at` | TIMESTAMP | Double-blind timestamp |

### `reviews`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `overall_rating` | DECIMAL | 1.0–5.0 |
| `rating_host_team`, `rating_hours_tasks`, `rating_accommodation`, `rating_learning_fun` | DECIMAL | Sub-ratings |
| `endorsements` | TEXT[] | Experiências vividas |
| `sdg_contributions` | INTEGER[] | ODS contribuídos |
| `is_visible` | BOOLEAN | False até double-blind |
| `submitted_at`, `became_visible_at` | TIMESTAMP | |

---

## Enums TypeScript

```typescript
type ProgramType = 'work_exchange' | 'social_impact' | 'eco'

type AccommodationType =
  | 'team_dorm' | 'shared_dorm' | 'private_room'
  | 'tent' | 'private_apartment' | 'other'

type ApplicationStatus =
  | 'pending' | 'pre_approved' | 'confirmed' | 'declined'
  | 'cancelled_by_traveler' | 'cancelled_by_host' | 'completed' | 'expired'

type SkillSlug =
  | 'eco' | 'hospitality_operational' | 'hands_on' | 'marketing'
  | 'household_chores' | 'social_impact' | 'teaching' | 'gastronomy'
  | 'hospitality_entertainment' | 'arts_culture' | 'child_elderly_care'
  | 'web_development'

type SDGGoal = 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17
```

---

> [!tip] Prisma Schema
> O schema completo em Prisma ORM está documentado em [[09 - Architecture#Modelo de Dados — Prisma Schema]].

*← [[05 - Screen Specs]] · → [[07 - API Spec]]*
