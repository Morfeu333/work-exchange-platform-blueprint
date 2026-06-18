---
title: PRD — Product Requirements Document
tags:
  - bmad/prd
  - platform/requirements
aliases:
  - PRD
  - Requirements
date: 2026-06-18
status: complete
related:
  - "[[01 - Product Brief]]"
  - "[[04 - User Flows]]"
  - "[[09 - Architecture]]"
---

# 02 — Product Requirements Document

> [!abstract] Escopo
> **25 Requisitos Funcionais** · **10 NFRs** · **8 Epics** · ~70 stories estimadas

## Epics

| Epic | Nome | FRs | Stories |
|------|------|-----|---------|
| [[#EPIC-001 Auth e Perfil\|EPIC-001]] | Auth e Perfil | FR-001 a FR-004 | 8–12 |
| [[#EPIC-002 Hosts e Posições\|EPIC-002]] | Hosts e Posições | FR-005 a FR-009 | 10–15 |
| [[#EPIC-003 Aplicações e Viagens\|EPIC-003]] | Aplicações e Viagens | FR-010 a FR-013 | 8–12 |
| [[#EPIC-004 Reviews\|EPIC-004]] | Reviews (Double-Blind) | FR-014, FR-015 | 5–7 |
| [[#EPIC-005 Planos e Pagamentos\|EPIC-005]] | Planos e Pagamentos | FR-016 a FR-019 | 8–10 |
| [[#EPIC-006 Mensagens\|EPIC-006]] | Mensagens | FR-020 | 4–6 |
| [[#EPIC-007 Academy\|EPIC-007]] | Academy | FR-021, FR-022 | 6–8 |
| [[#EPIC-008 Conteúdo\|EPIC-008]] | Conteúdo | FR-023 a FR-025 | 6–10 |

---

## EPIC-001: Auth e Perfil

### FR-001: Cadastro de Usuário
**Prioridade:** ==Must Have==

Cadastro com email/senha ou OAuth (Facebook, Google). Mínimo 18 anos.

- [ ] Email + senha funciona
- [ ] OAuth Facebook e Google funcionam
- [ ] Validação de idade mínima 18 anos
- [ ] Email único no sistema
- [ ] Aceite de termos obrigatório

### FR-002: Login e Autenticação
**Prioridade:** ==Must Have==

JWT com expiração de 24h + refresh token de 30 dias.

### FR-003: Perfil do Viajante
**Prioridade:** ==Must Have==

Foto · bio · idiomas · habilidades · motivações · links sociais. Indicador de completude 0–100%.

### FR-004: Perfil Público
**Prioridade:** ==Must Have==

URL pública `/{slug}` com foto, bio, badges e reviews recebidas (após double-blind).

---

## EPIC-002: Hosts e Posições

### FR-005: Cadastro de Host
**Prioridade:** ==Must Have== · Gratuito

### FR-006: Verificação de Host
**Prioridade:** ==Must Have==

> [!warning] Processo Manual
> Equipe verifica: endereço no Maps, redes sociais, documentação. Status: `pending → verified | rejected`. Host verificado ganha badge ✓.

### FR-007: Criação de Posição
**Prioridade:** ==Must Have==

Todos os campos: tipo de programa, skills, horas/semana, acomodação, refeições, extras, duração, disponibilidade, restrições.

### FR-008: Busca e Filtros
**Prioridade:** ==Must Have== · Público (sem login)

10+ dimensões: programa · região · tipo de host · skill · estilo · disponibilidade · highlights · SDGs. URL compartilhável com filtros. Ver [[03 - Sitemap e Rotas#Query Parameters do Search]].

### FR-009: Detalhe de Posição
**Prioridade:** ==Must Have==

5 tabs: The Exchange · Reviews · Photos · Your Host · Map. Ver [[05 - Screen Specs#TELA 03 Detalhe de Posição]].

---

## EPIC-003: Aplicações e Viagens

### FR-010: Enviar Aplicação
**Prioridade:** ==Must Have== · Apenas membros pagos

Formulário: mensagem + datas propostas. Host notificado por email.

### FR-011: Gerenciar Aplicações (Host)
**Prioridade:** ==Must Have==

Host pode: pré-aprovar · recusar · enviar mensagem. Ver [[08 - Business Logic#Fluxo de Aplicação]].

### FR-012: Confirmar Viagem
**Prioridade:** ==Must Have==

Viajante confirma após pré-aprovação → acordo formal registrado → WP Safeguard ativado automaticamente.

### FR-013: Wishlist
**Prioridade:** ==Should Have==

Ícone coração em cada posição. Página `/wishlist` com posições salvas.

---

## EPIC-004: Reviews (Double-Blind)

### FR-014: Publicar Review
**Prioridade:** ==Must Have==

> [!important] Regra Double-Blind
> Reviews ficam em hold até ambos publicarem OU após 14 dias. Detalhes: [[08 - Business Logic#Sistema de Reviews Double-Blind]].

Rating geral (1–5★) + 4 sub-ratings + endorsements + SDGs + texto.

### FR-015: Moderação de Reviews
**Prioridade:** ==Should Have==

Usuários reportam → Admin modera (aprovar ou remover).

---

## EPIC-005: Planos e Pagamentos

### FR-016: Página de Planos (`/get_verified`)
**Prioridade:** ==Must Have==

Toggle Solo/Casal · 3 planos por categoria · FAQ · stats · depoimentos.

### FR-017: Checkout via Stripe
**Prioridade:** ==Must Have==

Webhook Stripe atualiza membership. Plano ativo por 365 dias.

### FR-018: Plano para Casais
**Prioridade:** ==Should Have==

Comprador convida parceiro via email. Parceiro aceita e recebe benefícios do mesmo plano.

### FR-019: WP Safeguard
**Prioridade:** ==Must Have==

Ticket → investigação ≤ 24h → reembolso até limite do plano. Ver [[08 - Business Logic#WP Safeguard]].

---

## EPIC-006: Mensagens

### FR-020: Sistema de Mensagens
**Prioridade:** ==Must Have==

Thread por aplicação · inbox · notificação email · lidas/não lidas.

---

## EPIC-007: Academy

### FR-021: Academy Index
**Prioridade:** ==Should Have==

3 tracks de vídeo. Track 1 gratuito p/ membros. Tracks 2+3 apenas Pack+.

### FR-022: Cursos e Aulas
**Prioridade:** ==Should Have==

Player de vídeo · progresso por usuário · certificado ao concluir 100% · badge no perfil.

---

## EPIC-008: Conteúdo

### FR-023: WP Life · FR-024: Blog · FR-025: Annual Awards
**Prioridade:** ==Could Have==

Ver [[01 - Product Brief]] para detalhes de propósito de cada feature.

---

## NFRs (Top 5)

> [!danger] Obrigatórios antes do lançamento
> - **NFR-001 Performance:** API < 300ms p95 · LCP < 2.5s
> - **NFR-003 Segurança:** JWT 24h · bcrypt cost 12 · OWASP Top 10
> - **NFR-004 Dados:** HTTPS · GDPR/LGPD · sem secrets em logs
> - **NFR-007 Responsividade:** Mobile 320px+ · Tablet · Desktop
> - **NFR-009 SEO:** SSR · Sitemap XML · Open Graph · Schema.org

Ver documento completo: `/Users/lucasautomatrix/docs/02-prd.md`

---

*← [[01 - Product Brief]] · → [[04 - User Flows]]*
