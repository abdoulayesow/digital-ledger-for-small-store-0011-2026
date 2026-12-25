# CLAUDE.md
This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
- Status: unfinished prototype. Sign-in and server sync do not work yet; see "Known problems" in README.md
- B'tiki: offline-first digital ledger PWA for small Guinean retailers and walking vendors
- Tracks daily sales, manages customer credit, and provides business visibility
- Replaces paper notebooks (cahiers) for sales tracking and credit management
- Target: non-literate users on low-end Android (Itel A18, 1GB RAM)
- Architecture principle: "The phone is the database. The server is the backup."

## Tech Stack
- Frontend: Next.js 16 + React 19 + TypeScript (app/ui/)
- Database: PostgreSQL via Neon + Prisma (app/db/)
- UI: custom components + Tailwind CSS
- Offline: IndexedDB via Dexie.js + custom sync engine
- Auth: Phone number + PIN, country code +224
- PWA: Service worker for installability and offline support

## Project Structure
```
app/
├── ui/                    # Frontend (Next.js App Router)
│   ├── app/              # Pages and API routes
│   ├── components/       # Custom components
│   └── lib/
│       ├── i18n/         # Translations (su.ts, ff.ts, man.ts, fr.ts)
│       ├── hooks/        # Custom hooks
│       ├── db/           # Dexie.js client-side database
│       └── utils/        # Utilities
└── db/                   # Backend database layer
    ├── prisma/
    │   └── schema.prisma
    └── lib/
        └── prisma.ts     # Prisma client singleton
```

## Development Commands
### UI (run from app/ui/)
- `npm run dev`          — Dev server (port 8000)
- `npm run build`        — Production build
- `npx tsc --noEmit`     — Type checking

### Database (run from app/db/)
- `npx prisma generate`      — Regenerate client after schema changes
- `npx prisma migrate dev`   — Create and apply migration
- `npx prisma db push`       — Push schema without migration
- `npx prisma studio`        — Visual database browser

## Domain Model
### Core Entities
- Retailer — App user (boutiquier/market woman/ambulant), authenticated by phone
- Sale — Primary record of commerce:
  - Cash sale: amount recorded, money received, optionally linked to a customer
  - Credit sale: must be linked to a customer, creates a receivable
  - Anonymous sale: no customer required (quick cash sale)
- Payment — Customer repaying a credit sale (reduces their balance)
- Customer — Person who buys from the retailer; optional for cash sales, required for credit sales
- Reminder — WhatsApp/SMS debt collection message (V2 scope)

### Key Business Rules
- "Quick sale" is the #1 action — 1-2 taps max
- Cash sales don't require a customer
- Credit sales require a customer (creates receivable)
- All amounts in GNF (Guinean Franc), no decimals, large round numbers
- Common amounts: 500, 1000, 2000, 5000, 10000, 25000 GNF
- Dashboard shows: today's sales, cash collected, credit given, total receivables
- 1-2 tap maximum for core actions (quick cash sale: 1 tap, customer sale/credit/payment: 2 taps)
- Debts age-coded in credit tracking view: green (<7 days), yellow (7-14 days), red (>14 days)

## Conventions

### Currency
```typescript
new Intl.NumberFormat("fr-GN", {
  style: "currency", currency: "GNF", minimumFractionDigits: 0
}).format(amount)
```

### Phone Numbers
- Country code: +224 (Guinea)
- Format for display and storage

### i18n — 4 Languages
- Susu (su), Pular (ff), Malinké (man), French (fr)
- Icon-first, text-second design (60%+ users have limited literacy)
- Voice input/output is planned, not built
- All user-facing text must use translation hooks

### Offline-First Patterns
- All writes go to IndexedDB first via Dexie.js
- UUIDs generated client-side (work offline)
- Background sync to PostgreSQL when network available
- Last-write-wins conflict resolution
- Sync queue with retry on failure

### API Routes
```typescript
export async function GET(req: NextRequest, { params }: RouteParams) {
  const { session, error } = await requireSession()
  if (error) return error
  // implementation
}
```

### Components
- Reuse the components in app/ui/components/
- Touch targets ≥ 48dp
- High contrast, large fonts (≥16sp)
- Dark mode default (battery optimization)

## Target Device Constraints
- Itel A18: 1GB RAM, Android Go
- App size: < 10 MB installed
- Load time: < 3 seconds
- Data usage: < 1 MB/day
- Storage: < 50 MB for 1 year of data
- No background GPS, minimal battery usage
- Screen: 5-6" at 720p

## Product Principles (Non-Negotiable)
1. Offline is the default, not the exception
2. If you can use WhatsApp, you can use B'tiki
3. Notebook mental model — not an accounting system
4. Recover money, not just track it
5. Trust through transparency — user owns their data
6. Guinean first, then West African
