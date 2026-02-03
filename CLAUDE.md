# TradeStack - Trading Confluence Journal

## Quick Start
```bash
cd app && pnpm dev    # http://localhost:3000
```

## Tech Stack
- Nuxt 4.3 + Vue 3 + TypeScript
- Nuxt UI 4.4 + Tailwind CSS 4
- pnpm

## Project Structure
```
app/
├── app/
│   ├── app.vue                 # Root (UApp + NuxtPage)
│   ├── assets/css/main.css     # Tailwind + Nuxt UI imports (required!)
│   ├── pages/
│   │   ├── index.vue           # Redirect to /journal
│   │   └── journal.vue         # Trade card list
│   └── components/
│       └── TradeCard.vue       # Reusable trade card
├── nuxt.config.ts              # Must include: css: ['~/assets/css/main.css']
└── package.json
```

## Critical Setup (Tailwind CSS 4 + Nuxt UI 4)
The `main.css` file is required for styles to work:
```css
@import "tailwindcss" theme(static);
@import "@nuxt/ui";
```

## Pages
| Route | File | Description |
|-------|------|-------------|
| `/journal` | `pages/journal.vue` | Trade card list |
| `/entry` | `pages/entry.vue` | New trade form (planned) |
| `/analytics` | `pages/analytics.vue` | Pattern extraction (planned) |

## Trade Data Schema
```typescript
interface Trade {
  id: number
  ticker: string
  direction: 'long' | 'short'
  date: string
  pnl: number
  score: number  // Confluence score 0-100
  tags: string[] // Execution criteria used
}
```

## Execution Criteria Categories
- **Market Structure**: FVG, Compression, Absorption, Wyckoff, Significant Levels
- **Indicators**: EMA Cross, MFI, Stoch RSI
- **Context**: Recent Dips, Sector News, Regime Isolation, Mean Reversion, Trend Continuation
- **Pattern Extraction**: Gut Feeling (for AI tagging)

## Conventions
- Dark theme (bg-gray-950)
- Use Nuxt UI components (UCard, UBadge, UButton)
- TypeScript with `lang="ts"` on script blocks
- Auto-imports enabled (no need to import ref, computed, etc.)
