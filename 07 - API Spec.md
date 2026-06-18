---
title: API Spec — Endpoints REST
tags:
  - bmad/api-spec
  - platform/api
  - tech/rest
aliases:
  - API Spec
  - API
  - Endpoints
date: 2026-06-18
status: complete
related:
  - "[[06 - Data Model]]"
  - "[[08 - Business Logic]]"
  - "[[09 - Architecture]]"
---

# 07 — API Spec

> [!abstract] Base URL: `https://api.{dominio}.com/v1` · Auth: `Bearer {jwt_token}` · 50+ endpoints

## Convenções

```
[AUTH]         → requer token JWT válido
[MEMBER]       → requer membership ativa
[HOST_OWNER]   → requer ser manager do host
[ADMIN]        → requer role admin

Paginação: ?page=1&per_page=20
Erro padrão: { "error": "msg", "code": "CODE", "details": {} }
```

---

## Auth

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| POST | `/auth/register` | Criar conta |
| POST | `/auth/login` | Login email/senha |
| POST | `/auth/facebook` | OAuth Facebook |
| POST | `/auth/google` | OAuth Google |
| DELETE | `/auth/logout` `[AUTH]` | Invalidar token |
| POST | `/auth/password/reset` | Solicitar reset |
| PUT | `/auth/password/reset` | Confirmar nova senha |

---

## Usuários

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/users/me` `[AUTH]` | Perfil completo + membership ativa |
| PUT | `/users/me` `[AUTH]` | Atualizar bio, idiomas, skills |
| PUT | `/users/me/avatar` `[AUTH]` | Upload foto (multipart) |
| GET | `/users/:slug` | Perfil público |

---

## Hosts e Posições

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/hosts` | Browse com filtros |
| GET | `/hosts/:id` | Detalhes do host |
| POST | `/hosts` `[AUTH]` | Criar host |
| PUT | `/hosts/:id` `[AUTH][HOST_OWNER]` | Atualizar host |
| GET | `/positions` | Browse posições |
| GET | `/positions/:id` | Detalhe + badges + wishlist status |
| GET | `/positions/:id/reviews` | Reviews com sumário |
| GET | `/positions/:id/community/past` | Ex-voluntários |
| GET | `/positions/:id/community/future` `[AUTH][MEMBER]` | Futuros voluntários |
| POST | `/positions` `[AUTH][HOST_OWNER]` | Criar posição |
| PUT | `/positions/:id` `[AUTH][HOST_OWNER]` | Atualizar |
| DELETE | `/positions/:id` `[AUTH][HOST_OWNER]` | Arquivar |

### Query Params de Busca (`GET /positions`)

```
?program_type=work_exchange
?region=europe&country=spain&city=barcelona
?host_type[]=hostel&host_type[]=farm
?skill[]=teaching&skill[]=eco
?location_category[]=beach
?endorsement[]=nature
?month[]=8
?top_host=true
?higher_acceptance_chance=true
?accepts_couples=true
?last_minute=true
?sdg[]=15
?sort=relevance|rating|newest
?page=1&per_page=20
```

---

## Aplicações

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/applications` `[AUTH]` | Minhas aplicações (viajante) |
| POST | `/applications` `[AUTH][MEMBER]` | Enviar aplicação |
| DELETE | `/applications/:id` `[AUTH]` | Cancelar (apenas pending) |
| POST | `/applications/:id/confirm` `[AUTH][MEMBER]` | Confirmar após pré-aprovação |
| GET | `/host/applications` `[AUTH][HOST_OWNER]` | Aplicações recebidas |
| POST | `/host/applications/:id/pre_approve` `[AUTH][HOST_OWNER]` | Pré-aprovar |
| POST | `/host/applications/:id/decline` `[AUTH][HOST_OWNER]` | Recusar |

### POST `/applications` — Exemplo

```json
{
  "position_id": 789,
  "message": "Olá! Sou apaixonada por viagens e tenho experiência em...",
  "proposed_start_date": "2026-08-01",
  "proposed_end_date": "2026-08-28"
}
```

---

## Viagens, Reviews e Safeguard

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/trips` `[AUTH]` | Minhas viagens |
| GET | `/trips/:id` `[AUTH]` | Detalhes |
| POST | `/trips/:id/safeguard` `[AUTH][MEMBER]` | Acionar WP Safeguard |
| POST | `/reviews` `[AUTH]` | Publicar review pós-viagem |

### POST `/reviews` — Exemplo

```json
{
  "trip_id": 999,
  "overall_rating": 5.0,
  "rating_host_team": 5.0,
  "rating_hours_tasks": 4.5,
  "rating_accommodation": 5.0,
  "rating_learning_fun": 5.0,
  "review_text": "Experiência incrível! O host foi super receptivo...",
  "endorsements": ["meeting_travelers", "local_culture", "nature"],
  "sdg_contributions": [6, 15]
}
```

---

## Pagamentos

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/plans` | Lista de planos (público) |
| POST | `/payments/checkout` `[AUTH]` | Inicia Stripe Checkout |
| POST | `/payments/webhook` | Webhook Stripe (interno) |

### GET `/plans` — Response

```json
{
  "solo": [
    {
      "slug": "solo",
      "name": "Solo Trips",
      "price_usd": 59,
      "validity_days": 365,
      "safeguard_limit_usd": 59,
      "most_popular": false
    },
    {
      "slug": "extended_insurance_bundle",
      "name": "Solo Pack",
      "price_usd": 109,
      "safeguard_limit_usd": 199,
      "most_popular": true
    }
  ],
  "couples": [ ... ]
}
```

---

## Academy, WP Life, Awards

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/academy/tracks` | Todos os tracks |
| GET | `/academy/courses/:slug` | Curso com aulas |
| POST | `/academy/lessons/:id/complete` `[AUTH]` | Marcar aula concluída |
| GET | `/academy/my-progress` `[AUTH]` | Progresso do usuário |
| GET | `/wp-life` | Episódios (filtro: `?region_collection_id=600`) |
| GET | `/annual-awards` | Award atual com candidatos |
| POST | `/annual-awards/:nomination_id/vote` `[AUTH]` | Votar |

---

## Rate Limiting

> [!warning] Limites por Endpoint
> ```
> POST /auth/login          → 5 tentativas / 15min / IP
> POST /auth/register       → 3 registros / hora / IP
> POST /applications        → 10 aplicações / hora / usuário
> POST /messages            → 60 mensagens / hora / usuário
> GET  /search              → 100 req/min / IP
> ```

Ver regras completas de negócio em [[08 - Business Logic#Segurança]].

---

*← [[06 - Data Model]] · → [[08 - Business Logic]]*
