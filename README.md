# B'tiki: a digital ledger for small shops

A web app designed to replace the paper notebook that small shops in Guinea use to track sales and customer credit.

**Status:** unfinished prototype, built in early 2026. The screens for customers, sales, credit and payments work and save on the device, but **sign-in and server sync do not work yet**, so you cannot use it from a fresh copy. There are no results from real shops to report.

## The problem it is designed for

- **Phones:** low-end Android devices with about 1 GB of RAM
- **Connection:** often missing, so nothing should depend on it
- **Users:** many are not comfortable reading, so screens cannot rely on long text

The rule behind the design: **the phone is the database, and the server is the backup.**

## What works once signed in

- Add customers, and record cash sales, credit and payments
- See what each customer owes
- Data is saved on the device (IndexedDB) and survives a reload
- Language files for French, Susu, Pular and Maninka

## Known problems

- **The server cannot reach its database.** Prisma 7 needs a database adapter, and `app/ui/lib/prisma.ts` creates the client without one. Creating an account, signing in and syncing all fail with an error 500.
- **The demo button returns to the login page.** It turns on demo mode in the browser, but sets no session cookie, and `app/ui/middleware.ts` requires one.
- The sign-in tests use a mocked database, so they do not catch this.

## Run the checks

You need Node.js 24.

```bash
cd app/ui
npm ci
npm test
npm run lint
npx tsc --noEmit
```

`npm run dev` starts the app on http://localhost:8000, up to the login page.

## Where things are

- `app/ui`: the app (Next.js, React, TypeScript, Dexie), its API routes and the sync code
- `app/db`: the PostgreSQL schema (Prisma)
- `docs/product`: personas, product vision and story map

## License

MIT
