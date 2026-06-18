---
title: Sitemap e Rotas
tags:
  - bmad/sitemap
  - platform/routes
aliases:
  - Sitemap
  - Rotas
  - Routes
date: 2026-06-18
status: complete
related:
  - "[[05 - Screen Specs]]"
  - "[[07 - API Spec]]"
---

# 03 — Sitemap e Rotas

> [!abstract] 100+ rotas mapeadas por análise exaustiva do Worldpackers.com

## Mapa Visual

```mermaid
graph TD
    HOME["/"] --> SEARCH["/search"]
    HOME --> HIW["/how_it_works"]
    HOME --> PLANS["/get_verified"]
    HOME --> ACADEMY["/academy"]
    HOME --> WPLIFE["/wp_life"]
    HOME --> BLOG["/blog"]
    HOME --> AWARDS["/annual_awards"]
    HOME --> AUTH["/users/sign_in\n/users/sign_up"]

    SEARCH --> POS["/positions/:id"]
    POS --> POS_DETAIL["/positions/:id/details"]
    POS --> POS_REVIEWS["/positions/:id/reviews"]
    POS --> COMMUNITY["/positions/:id/travelers_community/*"]

    PLANS --> CHECKOUT["/payments/checkout"]

    AUTH --> DASH["/dashboard"]
    DASH --> APPS["/applications"]
    DASH --> TRIPS["/trips"]
    DASH --> MSGS["/messages"]
    DASH --> WISH["/wishlist"]

    AUTH --> HOST_DASH["/host/dashboard"]
    HOST_DASH --> HOST_POS["/host/positions"]
    HOST_DASH --> HOST_APPS["/host/applications"]
```

---

## Rotas Públicas

```
GET  /                           Homepage
GET  /how_it_works               Como funciona (10 passos)
GET  /volunteering               O que é voluntariado
GET  /safety                     Segurança
GET  /safety/safeguard           WP Safeguard
GET  /response_guarantee         Garantia de resposta
GET  /badges                     Sistema de badges
GET  /annual_awards              Prêmio anual
GET  /get_verified               Página de planos
GET  /get_verified/:plan_slug    Detalhes do plano
```

---

## Busca — Todos os Padrões

```
GET  /search                     Browse geral
GET  /search/work_exchange       Programa Work Exchange
GET  /search/social_impact       Programa Social Impact
GET  /search/eco                 Programa Eco

# Regiões
GET  /search/latin_america
GET  /search/south_america
GET  /search/north_america
GET  /search/central_america
GET  /search/europe
GET  /search/western_europe
GET  /search/eastern_europe
GET  /search/asia / southeast_asia / south_asia
GET  /search/africa / north_africa / subsaharan_africa
GET  /search/oceania
GET  /search/middle_east
GET  /search/caribbean

# Região + País + Cidade
GET  /search/europe/spain
GET  /search/europe/spain/barcelona

# Por tipo de host (27+)
GET  /search/type_hostel
GET  /search/type_home_stay
GET  /search/type_ngo
GET  /search/type_farm
GET  /search/type_eco_village
GET  /search/type_coliving
... (27 tipos)

# Por skill (12)
GET  /search/skill_eco
GET  /search/skill_teaching
GET  /search/skill_farming
... (12 skills)
```

### Query Parameters do Search

```
?program_type=work_exchange|social_impact|eco
?region=europe&country=spain&city=barcelona
?higher_acceptance_chance=true
?top_host=true
?accepts_partners=true
?last_minute_active=true
?months[]=6&months[]=7&months[]=8
?endorsement=meeting_locals
?endorsement=local_culture
?endorsement=nature
?endorsement=practice_english
?endorsement=sustainability
?location_categories[]=beach
?location_categories[]=mountain
?location_categories[]=farm
?sort=relevance|rating|newest|most_reviewed
?page=1&per_page=20
```

---

## Posições

```
GET  /positions/:id                           Detalhe (tab Exchange)
GET  /positions/:id/details                   Programa completo
GET  /positions/:id/reviews                   Todas as reviews
GET  /positions/:id/travelers_community/past_experiences
GET  /positions/:id/travelers_community/future_experiences  ← membros only

POST /positions_wish_list/add?volunteer_position_id=:id
DELETE /positions_wish_list/remove?volunteer_position_id=:id
```

---

## Academy

```
GET  /academy
GET  /academy/worldpackers_courses           Track 1
GET  /academy/travel_courses/sales           Track 2
GET  /academy/digital_nomad_courses/sales    Track 3
GET  /academy/courses/:slug
GET  /videos/:slug?collection_id=:id&order_position=:n
```

## WP Life

```
GET  /wp_life
GET  /wp_life?collection_id=598   ← LatAm
GET  /wp_life?collection_id=599   ← North America
GET  /wp_life?collection_id=600   ← West Europe
GET  /wp_life?collection_id=601   ← East Europe
GET  /wp_life?collection_id=603   ← Asia
GET  /wp_life?collection_id=604   ← Middle East
GET  /wp_life?collection_id=605   ← Africa
GET  /wp_life?collection_id=606   ← Oceania
GET  /wp_life/:slug
```

---

## Tracking Parameters

> [!note] Analytics
> ```
> ?source=web_home|web_search|web_discover_ab_full|web_get_verified
> ?tracking_source=web_home|web_search
> ?next_url=/positions/:id        ← redirect após login
> ?ref=apply_button               ← origem do clique
> ```

---

*← [[02 - PRD]] · → [[04 - User Flows]]*
