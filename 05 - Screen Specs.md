---
title: Screen Specs — Especificação de Telas
tags:
  - bmad/screen-specs
  - platform/ux
  - platform/ui
aliases:
  - Screen Specs
  - Telas
  - UI Specs
date: 2026-06-18
status: complete
related:
  - "[[04 - User Flows]]"
  - "[[10 - UI Components]]"
  - "[[03 - Sitemap e Rotas]]"
---

# 05 — Screen Specs

> [!abstract] 20 telas especificadas com componentes, campos, estados e layout. Para componentes reutilizáveis, ver [[10 - UI Components]].

## Tela 01: Homepage (`/`)

> [!example] Seções em Ordem
> 1. `<AnnouncementBar>` — banner global dismissível
> 2. `<Navbar>` — sticky, logo + links + auth buttons
> 3. **Hero** — H1 + subtexto + avatares sobrepostos + 2 CTAs + bg visual
> 4. **Tipos de Host** — grid 2→4 colunas + destinos populares como tags
> 5. **Stats Bar** — 4 contadores animados ao entrar na viewport
> 6. **WP Life** — carousel horizontal de episódios
> 7. **Features** — grid 3×2 de value props
> 8. **Depoimentos** — carousel infinito auto-play
> 9. **Academy** — 2 colunas: texto + cards de cursos em destaque
> 10. **Blog** — 2 colunas: texto + links de categorias
> 11. **App Mobile** — 2 colunas: screenshot + badges Store
> 12. `<Footer>` — 4-5 colunas de links + redes sociais

---

## Tela 02: Search (`/search`)

**Layout:** Sidebar filtros (desktop) | Área de resultados | Sidebar "Join community" (sticky, não-membros)

### Sidebar de Filtros
```
[Destino] — input texto + lista países
[Tipo de Programa] — 3 RadioCards clicáveis
[Destaques] — 3 ToggleCards
[Propósito (Endorsements)] — CheckboxList + colapso após 4
[Disponibilidade] — MonthGrid (6 meses futuros)
[Como você ajuda] — CheckboxList (12 skills)
[Tipo de Host] — CheckboxList (27+)
[Estilo] — CheckboxList (13)
```

### Resultados
- Seções curadas (sem filtro): temáticas regionais + WP Life strip
- Grid: 3 colunas desktop / 2 tablet / 1 mobile
- Cada item: `<PositionCard>`

---

## Tela 03: Detalhe de Posição (`/positions/:id`)

### 5 Tabs

#### Tab: The Exchange
```
O que você oferece:
  - Horas/semana (ícone ⏱)
  - Skills com descrição específica (ex: "Limpeza — quartos e áreas comuns")

O que você recebe:
  - Acomodação (ícone + tipo)
  - Refeições (café / almoço / jantar)
  - Extras: internet, lavanderia, cozinha, bebidas...
  - 3 badges segurança: Suporte WP · Host Verificado · WP Safeguard

Disponibilidade:
  - Grid de meses (toggle visual)
  - Min/Max semanas

Community:
  - Ex-voluntários: avatares clicáveis (público)
  - Futuros voluntários: lock para não-membros
```

#### Tab: Reviews
- Rating médio grande + 4 sub-ratings em grid 2×2
- Pills de endorsements com contagem
- Pills de SDGs com número
- Lista de reviews individuais: `<ReviewCard>`

#### Tab: Photos
- Grid 3 colunas · click → Lightbox com prev/next

#### Tab: Your Host
- Foto grande + nome + badges
- Response Rate: "Responde X% das mensagens"
- Response Time: "Menos de 1 dia"
- Outras posições do mesmo host
- Lock para info detalhada (não-membros)

#### Tab: Map
- Mapa interativo · pin · zoom nível bairro (privacidade)

---

## Tela 04: Página de Planos (`/get_verified`)

```
Header: H1 + subtexto + social proof ("273 tornaram-se membros hoje!")
Toggle: [Solo] [Casal/Amigos]
Grid: 3 cards de plano
  - Badge "Mais popular" (plano do meio)
  - Preço em USD grande
  - Botão CTA
  - Lista de features com ícones
Seções abaixo: value props · stats · depoimentos · FAQ accordion · CTA final
```

---

## Tela 05: Cadastro (`/users/sign_up`)

```
[Primeiro Nome] [Sobrenome]  ← mesma linha no desktop
[Email]
[Senha] com toggle mostrar/esconder
[País de nascimento] select com bandeiras + busca
[Data de nascimento] seletores dia/mês/ano
[ ] Aceito Termos e Política de Privacidade
[Botão: Criar conta]

─── ou continue com ───
[🔵 Facebook]  [Google]

"Já tem conta? Entrar"
```

---

## Tela 06: Academy (`/academy`)

```
Header: H1 + subtexto
3 cards de track:
  - Thumbnail · nome · descrição · "320+ aulas"
  - Badge: FREE ou PACK+
  - CTA "Explorar track"
```

## Tela 07: Curso (`/academy/courses/:slug`)

```
Header: breadcrumb · capa · mentor link · H1 · descrição · duração · rating
CTA Play → primeira aula não concluída

Tabs: [Mentor] [Aulas (N)] [Reviews (N)]
  Mentor: foto + bio + links
  Aulas: lista com thumbnail + título + duração + check/lock
  Reviews: rating + lista
```

---

## Tela 08: Annual Awards (`/annual_awards`)

```
Countdown timer (dd:hh:mm:ss)
Badge "3ª Edição · 2026"
Grid de projetos candidatos:
  - Vídeo/imagem · programa (Eco/Social) · país · SDGs · descrição
  - Botão "Votar" (modal confirmação)
CTA para não-logados: "Criar conta para votar"
Perks: entrada sorteio $200 · membros = voto duplo
```

---

## Tela 09: Dashboard Viajante (`/dashboard`)

```
Boas-vindas com nome
Status do plano (tipo · validade · dias restantes)
── ou ── CTA "Torne-se membro" se sem plano
Aplicações recentes (com status colorido)
Próximas viagens confirmadas
Wishlist preview
Progresso Academy
Notificações
```

---

## Componentes Globais

| Componente | Descrição |
|-----------|-----------|
| `<Navbar>` | Sticky · blur on scroll · badge notificações |
| `<Footer>` | 4 colunas + redes sociais + app badges |
| `<AnnouncementBar>` | Dismissível · salva em localStorage 24h |
| `<PlanGate>` | Overlay blur + lock + CTA para não-membros |
| `<Toast>` | success/error/info/warning · auto-dismiss 4s |
| `<SkeletonCard>` | Placeholder animado (shimmer) durante carregamento |
| `<EmptyState>` | Ilustração + texto + CTA para listas vazias |
| `<Cookie Banner>` | GDPR · opção mais privativa como padrão |

Ver [[10 - UI Components]] para especificação completa de todos os componentes.

---

*← [[04 - User Flows]] · → [[06 - Data Model]]*
