---
title: UI Components — Biblioteca de Componentes
tags:
  - bmad/ui-components
  - tech/react
  - tech/tailwind
aliases:
  - UI Components
  - Components
  - Componentes
date: 2026-06-18
status: complete
related:
  - "[[05 - Screen Specs]]"
  - "[[09 - Architecture]]"
---

# 10 — UI Components

> [!abstract] 25+ componentes TypeScript + React + Tailwind. Base: shadcn/ui (Radix UI). Acessibilidade WCAG 2.1 AA.

## Design Tokens

```typescript
// tailwind.config.ts
colors: {
  primary: {
    50: '#f0f9f4',
    500: '#22c55e',  // verde principal
    600: '#16a34a',
  },
  secondary: {
    500: '#f59e0b',  // âmbar (destaques)
  }
},
fontFamily: {
  sans: ['Inter var', 'sans-serif'],
  display: ['Cal Sans', 'Inter var', 'sans-serif'],
},
boxShadow: {
  card: '0 2px 8px rgba(0,0,0,0.08)',
  'card-hover': '0 8px 24px rgba(0,0,0,0.12)',
}
```

---

## Layout

### `<Navbar />`
```tsx
interface NavbarProps {
  user?: User | null  // null = anônimo
}
// Estados: Anônimo | Viajante logado | Host logado
// Mobile: hamburger → drawer full-screen
// Comportamento: sticky · backdrop-blur-md no scroll
// Badge no avatar se msgs não lidas
```

### `<AnnouncementBar />`
```tsx
interface AnnouncementBarProps {
  message: string
  linkText?: string
  linkHref?: string
  dismissible?: boolean  // default true — salva em localStorage 24h
  bgColor?: string       // Tailwind class
}
```

---

## Cards de Posição

### `<PositionCard />`

> [!example] Layout (280×360px)
> ```
> ┌─────────────────────────────┐
> │  [FOTO — 280×180px]         │
> │  ♥ wishlist  [badge TOP]    │
> ├─────────────────────────────┤
> │  🏠 Hostel · Barcelona, ES  │
> │  Help at the Reception      │
> │  ⏱ 20h/sem · 🛏 Shared Dorm│
> │  🍳 Breakfast · 📅 Jun-Dec  │
> │  ★ 4.9 · (47 reviews)      │
> └─────────────────────────────┘
> ```

```tsx
interface PositionCardProps {
  position: {
    id: number
    title: string
    host: { name: string; type: string; city: string; countryName: string }
    hoursPerWeek: number
    accommodationType: AccommodationType
    mealsIncluded: string[]
    avgRating?: number
    totalReviews: number
    badges: {
      isTopHost: boolean
      higherAcceptanceChance: boolean
      isLastMinute: boolean
      isNew: boolean
    }
    photos: string[]
  }
  isInWishlist?: boolean
  onWishlistToggle?: (id: number) => void
}
```

---

## Reviews

### `<ReviewSummary />`
```tsx
// Rating médio grande + grid 2×2 sub-ratings
// Pills de endorsements com contagem
// Pills de SDGs com ícone e número oficial da ONU
```

### `<ReviewCard />`
```tsx
// Avatar + nome + país + rating ★★★★★
// Texto da review
// Pills de endorsements
// Data relativa (ex: "2 meses atrás")
```

---

## Formulários

### `<ApplicationForm />`
```tsx
// DatePicker (apenas meses disponíveis da posição habilitados)
// Textarea mensagem (min 100 chars, max 2000)
// Dicas inline: "Por que você? O que pode oferecer?"
// Validação: datas nos meses disponíveis · duração min/max
```

### `<ReviewForm />`
```tsx
// StarRating interativo (1-5) para overall + 4 sub-ratings
// CheckboxGrid de endorsements (seleção múltipla)
// CheckboxGrid de SDGs com número e nome (1-17)
// Textarea obrigatória (min 50 chars)
```

---

## Busca

### `<SearchFilters />`

Seções colapsáveis com "Mostrar mais/menos" após 4 itens:
- `[Destino]` — texto + lista de países
- `[Tipo de Programa]` — 3 [[#RadioCard|RadioCards]] grandes
- `[Destaques]` — 3 ToggleCards
- `[Propósito]` — CheckboxList com colapso
- `[Disponibilidade]` — [[#MonthGrid|MonthGrid]]
- `[Como você ajuda]` — CheckboxList (12 skills)
- `[Tipo de Host]` — CheckboxList (27+)
- `[Estilo]` — CheckboxList (13)

---

## Planos

### `<PlanCard />`
```tsx
// Badge "Mais popular" (condicional)
// Preço em USD grande
// Lista de features com ✓ e links para detalhes
// "Além de tudo do plano anterior" (Pack Plus)
// CTA "Selecionar plano"
```

### `<PlanGate />`
```tsx
interface PlanGateProps {
  requiredPlan?: 'member' | 'pack'
  feature: string
  children: ReactNode
}
// Overlay blur + lock + "Esta feature requer Pack+"
// Botão → /get_verified
```

---

## Universais

### `<Badge />`
| Variante | Ícone | Cor |
|---------|-------|-----|
| `top_host` | 🏆 | Amarelo |
| `verified` | ✓ | Azul |
| `sustainable` | 🌿 | Verde |
| `last_minute` | ⏰ | Vermelho |
| `acceptance_chance` | 🚀 | Verde claro |
| `high_demand` | 🔥 | Laranja |
| `new` | ⭐ | Azul |

### `<MonthGrid />`
```tsx
interface MonthGridProps {
  available: number[]    // meses disponíveis [1-12]
  selected?: number[]    // selecionados pelo filtro
  onToggle?: (month: number) => void
  readonly?: boolean     // exibição vs. filtro interativo
}
// Grid 4×3: Jan Feb Mar Apr / May Jun Jul Aug / Sep Oct Nov Dec
```

### `<CounterAnimation />`
```tsx
// Inicia ao entrar no viewport (IntersectionObserver)
// Easing ease-out · duração configurável
// Usado na Stats Bar da homepage
```

### `<AvatarStack />`
```tsx
// [Avatar][Avatar][Avatar] +47 mais
// Sobreposição com ring branco
// Social proof · community sections
```

### `<StarRating />`
```tsx
// Estrelas cheias, meias, vazias
// Modo interativo: hover + click
// Tamanhos: sm | md | lg
```

### `<SkeletonCard />`
```tsx
// Shimmer animado (animate-pulse bg-gray-200)
// Mesmo tamanho do PositionCard
// Durante carregamento de listas
```

### `<EmptyState />`
```tsx
// Ilustração SVG + título + descrição + CTA
// Busca sem resultados · wishlist vazia · sem aplicações
```

### `<Toast />`
```tsx
// Via shadcn/ui useToast()
// success | error | info | warning
// Auto-dismiss 4s · max 3 simultâneos · bottom-right
```

### `<SDGBadge />`
```tsx
// Cada SDG: ícone + número + cor oficial ONU
// Exibido em reviews e posições
// Tamanhos: sm | md
```

---

> [!tip] Referências
> - Componentes base: [shadcn/ui](https://ui.shadcn.com)
> - Ícones: [Lucide React](https://lucide.dev)
> - Animações: [Framer Motion](https://www.framer.com/motion)

*← [[09 - Architecture]] · → [[00 - Home]]*
