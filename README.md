# Marketing Site

A product marketing site built with TanStack Start, React 19, and Tailwind CSS, deployed on Netlify.

## Features

- Product catalog with detail pages
- Responsive layout with alternating product showcase sections
- File-based routing via TanStack Router

## Tech Stack

- **Framework**: TanStack Start (SSR with Vite 7)
- **Frontend**: React 19, TanStack Router v1
- **Styling**: Tailwind CSS 4
- **Language**: TypeScript 5.7 (strict mode)
- **Deployment**: Netlify

## Getting Started

```bash
npm install
npm run dev
```

The dev server starts on [http://localhost:3000](http://localhost:3000).

## Build

```bash
npm run build
```

## Project Structure

```
src/
├── data/products.ts       # Product catalog data
├── routes/
│   ├── __root.tsx         # Root layout
│   ├── index.tsx          # Home page (product listing)
│   └── products/$productId.tsx  # Product detail page
├── router.tsx             # TanStack Router setup
└── styles.css             # Global styles
```
