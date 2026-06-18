---
title: Product Brief — Work Exchange Platform
tags:
  - bmad/product-brief
  - platform/business-model
  - platform/personas
aliases:
  - Product Brief
  - Visão do Produto
date: 2026-06-18
status: complete
related:
  - "[[02 - PRD]]"
  - "[[09 - Architecture]]"
---

# 01 — Product Brief

> [!abstract] Visão
> Plataforma marketplace que conecta viajantes voluntários a anfitriões que oferecem hospedagem em troca de colaboração. A plataforma garante segurança, transparência via reviews, suporte em emergências (safeguard) e conteúdo educativo.

## Modelo de Negócio

```mermaid
graph LR
    V[👤 Viajante\npaga plano anual] -->|aplica| P[🌐 Plataforma\nmarketplace]
    H[🏠 Host\ncadastra grátis] -->|publica vagas| P
    P -->|receita| R[$59–$159/ano\npor viajante]
    P -->|sem taxa| H
```

> [!success] Diferencial Competitivo
> - **Verificação manual** de todos os hosts pela equipe
> - **WP Safeguard**: reembolso de hospedagem emergencial se host não cumprir acordo
> - **Double-blind reviews**: transparência sem viés de pressão social
> - **Academy**: cursos para preparar viajantes antes de partir
> - **Comunidade**: 7.9M+ membros com perfis públicos e conexões

---

## Personas

### P1 — Ana, 24, Viajante Solo
#persona/traveler

> [!example] Perfil
> Recém-formada, quer viajar 6 meses com orçamento limitado. Tem habilidades em ensino de inglês, fotografia e culinária. **Medo:** lugares perigosos ou hosts que não respondem. **Desejo:** experiência cultural imersiva, não turismo raso.

### P2 — Carlos & Maria, 28/26, Casal
#persona/couple

Trabalham remotamente, querem viver 1 mês em fazenda orgânica. Buscam Europa do Leste e Ásia. Precisam de privacidade mínima e confirmação de que a plataforma aceita casais.

### P3 — Pedro, 45, Host (Hostel)
#persona/host

Dono de pequeno hostel em Barcelona. Precisa de ajuda na recepção e limpeza 20h/semana. Quer voluntários confiáveis que falem inglês e fiquem mínimo 2 semanas. **Problema atual:** ghosting após confirmação.

### P4 — João, 31, Nômade Digital
#persona/digital-nomad

Designer remoto. Quer experiência diferente da hospedagem convencional. Valoriza conexão com comunidade global e quer aprender idiomas.

---

## Planos e Preços

| Plano | Preço | Safeguard | Priority Support | Academy | Melhor para |
|-------|-------|-----------|-----------------|---------|-------------|
| Solo Trips | $59 | $59 | ✗ | Track 1 | Primeira viagem |
| **Solo Pack** | **$109** | **$199** | **✗** | **1+2** | **Mais popular** |
| Solo Pack Plus | $159 | $399 | ✓ | Todos | Viajantes frequentes |
| Partners Trips | $89 | $59 | ✗ | Track 1 | Casais iniciantes |
| Partners Pack | $149 | $199 | ✗ | 1+2 | Casais experientes |
| Partners Pack Plus | $219 | $399 | ✓ | Todos | Casais frequentes |

> [!warning] Importante
> Pagamento único anual. Sem renovação automática. Sem taxas adicionais por aplicação ou viagem.

---

## Métricas de Sucesso (KPIs)

- **CAC** (Custo de aquisição) < $15/membro
- **Conversão visitante → membro** 3–5%
- **Churn anual** < 30%
- **NPS** > 60
- **LTV** > 3× plano (renovação por 3+ anos)
- **Response rate** de hosts ≥ 90%
- **Safeguard claims** < 2% das viagens confirmadas

---

## Out of Scope (MVP)

- [ ] App mobile nativo (iOS/Android) — apenas PWA
- [ ] Pagamento mensal
- [ ] Recomendações com ML
- [ ] API pública para parceiros
- [ ] Programa de afiliados

---

*Ver [[02 - PRD]] para requisitos detalhados → [[09 - Architecture]] para decisões técnicas*
