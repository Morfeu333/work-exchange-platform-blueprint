---
title: User Flows — Todos os Fluxos
tags:
  - bmad/user-flows
  - platform/ux
aliases:
  - User Flows
  - Fluxos
date: 2026-06-18
status: complete
related:
  - "[[02 - PRD]]"
  - "[[05 - Screen Specs]]"
  - "[[08 - Business Logic]]"
---

# 04 — User Flows

> [!abstract] 11 fluxos completos cobrindo todos os papéis: Viajante · Host · Admin

## Fluxo 1: Descoberta e Cadastro

```mermaid
flowchart TD
    A[Visitante chega ao site] --> B[Homepage]
    B --> C{Ação}
    C -->|Quer aplicar| D[/positions/:id]
    C -->|Quer explorar| E[/search]
    E --> D
    D -->|Clica Apply| F{Logado?}
    F -->|Não| G[/users/sign_up]
    F -->|Sim, mas sem plano| H[/get_verified]
    F -->|Sim, membro| I[Formulário de Aplicação]
    G --> H
    H --> J[Stripe Checkout]
    J --> I
```

## Fluxo 2: Compra de Plano

```mermaid
flowchart LR
    A[/get_verified] --> B{Toggle\nSolo / Casal}
    B --> C[3 planos exibidos]
    C --> D[Seleciona plano]
    D --> E[Stripe Checkout]
    E --> F{Pagamento}
    F -->|Sucesso| G[Membership ativa\n365 dias]
    F -->|Falha| H[Retry / outro cartão]
    G --> I[Email boas-vindas]
    G --> J[Redirect → /dashboard\nou posição de origem]
```

## Fluxo 3: Busca e Aplicação

```mermaid
flowchart TD
    A[/dashboard] --> B[/search com filtros]
    B --> C[Grid de position cards]
    C --> D[Clica em posição]
    D --> E[/positions/:id]
    E --> F{Tab ativo}
    F --> G[The Exchange]
    F --> H[Reviews]
    F --> I[Photos]
    F --> J[Your Host]
    F --> K[Map]
    E --> L[Apply Now]
    L --> M[Formulário]
    M --> N[Mensagem + datas]
    N --> O[status: pending]
    O --> P[Host notificado]
```

## Fluxo 4: Pré-aprovação → Confirmação

```mermaid
sequenceDiagram
    participant V as Viajante
    participant P as Plataforma
    participant H as Host

    H->>P: Pré-aprova aplicação
    P->>V: Email "Você foi pré-aprovado!"
    V->>P: Revisa acordo formal
    note over V,P: datas, horas, acomodação, refeições
    V->>P: Confirma viagem
    P->>H: Notifica confirmação
    P->>V: WP Safeguard ativado
    note over V,H: Acordo formal registrado
```

## Fluxo 5: Reviews (Double-Blind)

> [!important] Regra Central
> Reviews ficam em **hold** até ambos publicarem. Se apenas um publicou, após 14 dias a review fica visível de qualquer forma. Isso evita viés de reciprocidade.

```mermaid
sequenceDiagram
    participant V as Viajante
    participant P as Plataforma
    participant H as Host

    Note over V,H: Viagem concluída
    P->>V: "Publique sua review (14 dias)"
    P->>H: "Publique sua review (14 dias)"

    alt Ambos publicam
        V->>P: Publica review do host
        H->>P: Publica review do viajante
        P->>V: Ambas ficam visíveis
        P->>H: Ambas ficam visíveis
    else Apenas um publica
        V->>P: Publica review
        Note over P: Hold por 14 dias
        P->>P: Cron: após 14 dias
        P->>V: Review agora visível
    end
```

## Fluxo 6: WP Safeguard

```mermaid
flowchart TD
    A[Problema durante a estadia] --> B[Viajante aciona Suporte]
    B --> C[Equipe notificada ≤ 2h]
    C --> D[Investigação com ambas as partes]
    D --> E{Safeguard\naplicável?}
    E -->|Sim| F[Viajante pode sair]
    F --> G[Plataforma cobre hospedagem\naté limite do plano]
    G --> H[$59 / $199 / $399]
    E -->|Não| I[Equipe explica motivo\nMediação disponível]
```

## Fluxo 7: Host — Cadastro e Verificação

```
1. Cria conta → tipo: Host
2. Preenche perfil: nome, tipo, localização, descrição, fotos
3. Submete para revisão
4. Equipe verifica (1–5 dias úteis)
5. Aprovado → badge ✓ Verified Host → aparece na busca
6. Rejeitado → recebe motivo → pode corrigir e re-submeter
```

## Fluxo 8: Host — Gerenciar Posições e Aplicações

```
Dashboard → Lista de aplicações pendentes
  → Para cada aplicação:
    - Ver perfil do viajante (foto, bio, idiomas, badges)
    - Pré-aprovar → notifica viajante
    - Recusar → com mensagem opcional
    - Enviar mensagem → tirar dúvidas primeiro

  → Após pré-aprovação:
    - Viajante confirma
    - Aparece em /host/volunteers
    - Review disponível após a viagem
```

## Fluxo 9: Academy

```
/academy → Escolhe track → Lista de cursos
→ /academy/courses/:slug → Lista de aulas
→ /videos/:slug → Assiste aula → Marca como concluída
→ Ao completar 100%: certificado + badge no perfil
→ Badge aumenta visibilidade para hosts
```

## Fluxo 10: Annual Awards

```
/annual_awards → Ver countdown + projetos candidatos
→ Anônimo: "Criar conta para votar"
→ Logado: Clicar "Votar" → modal de confirmação
  - Membros verificados: voto duplo (peso 2)
  - Todos: entrada no sorteio de $200
→ Resultado anunciado na data definida
→ $20k distribuídos para top 10 projetos
```

## Fluxo 11: WP Life

```
/wp_life → Grid de episódios (thumbnails retratos)
→ Filtro por região (8 tabs)
→ Clica em episódio → /wp_life/:slug
→ Embed do Instagram ou vídeo nativo
→ Episódios relacionados
```

---

## Matriz de Acesso

| Funcionalidade | Anônimo | Gratuito | Membro Pago | Host | Admin |
|----------------|---------|----------|-------------|------|-------|
| Browse posições | ✓ | ✓ | ✓ | ✓ | ✓ |
| Ver detalhe posição | ✓ | ✓ | ✓ | ✓ | ✓ |
| Ver reviews públicas | ✓ | ✓ | ✓ | ✓ | ✓ |
| Salvar wishlist | ✗ | ✓ | ✓ | ✓ | ✓ |
| **Aplicar para host** | ✗ | ✗ | **✓** | ✗ | ✓ |
| Ver info completa do host | ✗ | ✗ | ✓ | ✓ | ✓ |
| Ver voluntários futuros | ✗ | ✗ | ✓ | ✓ | ✓ |
| WP Safeguard | ✗ | ✗ | ✓ | ✗ | ✓ |
| Academy Track 1 | ✗ | ✗ | ✓ | ✗ | ✓ |
| Academy Tracks 2+3 | ✗ | ✗ | Pack+ | ✗ | ✓ |
| Votar no Award | ✗ | ✓ | ✓ (2×) | ✓ | ✓ |
| Criar posição | ✗ | ✗ | ✗ | ✓ | ✓ |
| Verificar hosts | ✗ | ✗ | ✗ | ✗ | ✓ |

---

*← [[03 - Sitemap e Rotas]] · → [[05 - Screen Specs]]*
