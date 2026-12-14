# BlackInkPaper storefront

Customer-facing storefront for BlackInkPaper, an online shop for original artwork and prints. It covers browsing, product pages, cart and checkout, accounts, and a blog.

**Live:** https://blackinkpaper-store.vercel.app

## Stack

- Next.js 16 (App Router), React 19, TypeScript
- TanStack Query for server state, Zod for validation, React Hook Form
- Tailwind CSS v4 with Radix UI primitives
- Vitest for tests, Biome for linting and formatting

The backend is a separate ASP.NET Core API (PostgreSQL), which the storefront reaches through `NEXT_PUBLIC_API_URL`.

## Layout

```
src/
  app/        routes: store, account, login, register, contact, blog, admin
  features/   auth, checkout, storefront (components, hooks, API calls per feature)
  services/   shared API clients
  lib/        utilities
docs/         API contract, client integration notes, flow write-ups
```

## Running locally

Requires Node.js 20.9 or later (Next.js 16 minimum).

```bash
npm install
echo "NEXT_PUBLIC_API_URL=<your API base URL>" > .env.local
npm run dev
```

```bash
npm test        # vitest
npm run lint    # biome
```
