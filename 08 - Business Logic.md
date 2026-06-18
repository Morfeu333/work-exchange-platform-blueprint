---
title: Business Logic — Regras de Negócio
tags:
  - bmad/business-logic
  - platform/rules
aliases:
  - Business Logic
  - Regras de Negócio
date: 2026-06-18
status: complete
related:
  - "[[06 - Data Model]]"
  - "[[07 - API Spec]]"
  - "[[04 - User Flows]]"
---

# 08 — Business Logic

> [!abstract] Regras centrais: Double-Blind Reviews · WP Safeguard · Algoritmo de Busca · Verificação de Host · Controle de Acesso

## Controle de Acesso

```mermaid
graph LR
    A[Anônimo] -->|cadastro| B[Gratuito]
    B -->|compra plano| C[Membro Pago]
    A -->|cadastra como host| D[Host]
    C --> E{Pack+?}
    E -->|sim| F[Academy Tracks 2+3\nPriority Support]
    E -->|não| G[Track 1 apenas]
```

> [!important] Regra de Acesso
> Apenas **membros pagos com membership ativa** podem enviar aplicações. Verificação em tempo real: `SELECT valid_until > NOW() FROM memberships WHERE user_id = :id AND payment_status = 'completed'`

---

## Fluxo de Aplicação

### Estados e Transições

```
pending
  ├── → pre_approved   (host aprova)
  │       ├── → confirmed          (viajante confirma)
  │       │       ├── → completed   (trip finalizada)
  │       │       └── → cancelled_by_host | cancelled_by_traveler
  │       └── → cancelled_by_traveler (desiste antes de confirmar)
  └── → declined       (host recusa)
  └── → expired        (sem resposta em 30 dias — cron job diário)
```

> [!warning] Expiração Automática
> Aplicações `pending` são automaticamente expiradas após **30 dias** sem resposta. Cron job diário às 00:00 UTC.

---

## Sistema de Reviews (Double-Blind)

> [!important] A Regra Mais Importante
> Reviews ficam em **hold** até que AMBOS (viajante e host) publiquem OU até 14 dias após o fim da viagem.
>
> **Por quê?** Evita viés de reciprocidade — ninguém dá 5★ com medo de receber uma nota ruim em troca.

### Algoritmo

```typescript
async function onReviewSubmit(review_id) {
  const review = db.reviews.findOne(review_id)
  review.is_visible = false  // hold

  const otherReview = db.reviews.findOne({
    trip_id: review.trip_id,
    reviewer_user_id: { $ne: review.reviewer_user_id }
  })

  if (otherReview?.submitted_at) {
    // Ambos submeteram → tornar ambas visíveis AGORA
    review.is_visible = true
    otherReview.is_visible = true
    updateAllRatings(review.trip_id)
  }
  // Se só um: cron job verifica diariamente e publica após 14 dias
}
```

### Cálculo de Sub-ratings

Review do host pelo viajante tem 4 dimensões:
- **Host & Team** — receptividade, comunicação, hospitalidade
- **Hours & Tasks** — carga razoável, tarefas como descritas
- **Accommodation** — qualidade x descrição
- **Learning & Fun** — valor da experiência

---

## WP Safeguard

### Limites por Plano

| Plano | Limite |
|-------|--------|
| Solo / Partners Trips | $59 |
| Solo / Partners Pack | $199 |
| Solo / Partners Pack Plus | $399 |

### Condições de Elegibilidade

- [ ] Membership ativa no momento da reclamação
- [ ] Viagem confirmada na plataforma (`status = 'confirmed'`)
- [ ] Problema ocorreu durante o período acordado
- [ ] Host não cumpriu o acordo formal
- [ ] Sem claim anterior para a mesma viagem

### Processo

```
Ticket aberto pelo viajante
  → Equipe notificada em ≤ 2h
  → Investigação com host e viajante
  → Decisão em ≤ 24h
  → Se aprovado: reembolso via Stripe (mesmo método de pagamento)
```

---

## Badge Top Host — Critérios

```typescript
const isTopHost =
  host.total_reviews >= 10 &&
  host.avg_rating >= 4.7 &&
  host.response_rate >= 90 &&       // % de msgs respondidas (90 dias)
  host.response_time_hours <= 48 && // tempo médio de resposta
  !hasApprovedSafeguardClaim(host_id, 12)  // últimos 12 meses
```

Recalculado por cron job semanal.

---

## Algoritmo de Relevância da Busca

```sql
score =
  (avg_rating * 10)                    -- max 50 pts
  + (LEAST(total_reviews, 30) * 1.5)  -- max 45 pts
  + (is_top_host ? 20 : 0)
  + (higher_acceptance_chance ? 15 : 0)
  + (is_last_minute ? 10 : 0)
  + freshness_score                    -- mais recente = mais relevante
  + (has_photos ? 0 : -20)            -- penalidade: sem fotos
```

---

## Completude do Perfil do Viajante

| Item | Peso |
|------|------|
| Foto de perfil | 20% |
| Bio (>50 chars) | 20% |
| Idiomas (≥1) | 15% |
| Skills oferecidas (≥1) | 15% |
| Motivações preenchidas | 15% |
| Redes sociais (≥1) | 15% |

> [!tip] Perfil completo = mais aprovações
> Hosts preferem viajantes com perfil ≥ 80%. Badge de "Outstanding Worldpacker" requer completude total + certificado da Academy.

---

## Notificações — Mapa

| Evento | Destinatário | Canal |
|--------|-------------|-------|
| Nova aplicação | Host | Email + in-app |
| Pré-aprovação | Viajante | Email + in-app |
| Recusa | Viajante | Email + in-app |
| Viagem confirmada | Ambos | Email + in-app |
| Review disponível | Ambos | Email + in-app |
| Ambos publicaram review | Ambos | Email + in-app |
| Membership expira (30 dias) | Viajante | Email |
| Safeguard ticket aberto | Suporte | Email interno urgente |

> [!note] Rate Limiting de Email
> Máximo 3 emails/usuário/24h (exceto transacionais críticos). 5+ mensagens não lidas → digest único.

---

## Segurança

```
POST /auth/login          → 5 tentativas / 15min / IP
POST /auth/register       → 3 registros / hora / IP
POST /applications        → 10 / hora / usuário
POST /messages            → 60 / hora / usuário
GET  /search              → 100 req/min / IP
```

**Proteção adicional:**
- hCaptcha invisível no cadastro e login
- Verificação de email antes de aplicar
- Perfil mínimo 30% para aplicar

---

*← [[07 - API Spec]] · → [[09 - Architecture]]*
