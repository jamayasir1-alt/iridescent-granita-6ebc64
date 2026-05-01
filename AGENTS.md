# AGENTS.md

This document describes the project architecture and conventions for AI agents working on this codebase.

## Project Overview

A product marketing site built with TanStack Start, deployed on Netlify. Displays a catalog of products with individual detail pages.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | TanStack Start |
| Frontend | React 19, TanStack Router v1 |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 |
| Language | TypeScript 5.7 (strict mode) |
| Deployment | Netlify |

## Directory Structure

```
src/
├── data/
│   └── products.ts          # Product catalog: id, name, shortDescription, price, image, description
├── routes/
│   ├── __root.tsx           # Root layout wrapping all pages
│   ├── index.tsx            # Home: alternating product showcase grid
│   └── products/
│       └── $productId.tsx   # Product detail page
├── router.tsx               # TanStack Router instantiation with scroll restoration
└── styles.css               # Tailwind imports + CSS custom properties
public/
├── favicon.ico
└── placeholder.png          # Default product image placeholder
```

## Key Concepts

### File-Based Routing (TanStack Router)

Routes are defined by files in `src/routes/`:

- `__root.tsx` — root layout wrapping all pages
- `index.tsx` — maps to `/`
- `products/$productId.tsx` — maps to `/products/:productId`
- `api.*.ts` files — server API endpoints

### Data

Product data lives in `src/data/products.ts` as a static typed array. Each product has: `id`, `name`, `shortDescription`, `description`, `price`, `image`.

### Adding Features

- **New pages**: add a file under `src/routes/`
- **API endpoints**: add `src/routes/api.*.ts` files
- **Server functions**: use TanStack Start's `createServerFn` (see `.agents/skills/tanstack-start-server-functions/SKILL.md`)
- **Forms**: see `.agents/skills/netlify-forms-tanstack/SKILL.md`
- **Auth**: see `.agents/skills/tanstack-start-identity/SKILL.md`

## Configuration Files

| File | Purpose |
|------|---------|
| `vite.config.ts` | Vite plugins: TanStack Start, Netlify, Tailwind |
| `tsconfig.json` | TypeScript config with `@/*` path alias for `src/*` |
| `netlify.toml` | Build command (`vite build`), publish dir (`dist/client`), dev server (port 8888 → 3000) |

## Development Commands

```bash
npm run dev      # Start Vite dev server on port 3000
npm run build    # Production build
```

Use the Netlify CLI (`netlify dev`) for local emulation of Netlify features on port 8888.

## Conventions

### Naming
- Components: PascalCase
- Utilities/hooks: camelCase
- Routes: kebab-case files

### Styling
- Tailwind CSS utility classes for all styling
- CSS variables for theme tokens in `styles.css`

### TypeScript
- Strict mode enabled
- Import paths use `@/` alias (maps to `src/`)
- Type-only imports with `type` keyword
