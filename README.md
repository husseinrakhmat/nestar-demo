# Nestar Web — Prototype

Early prototype of the **Nestar** real-estate marketplace web client. I used it to plan the routes, page layouts and homepage sections before building the full client.

**Stack:** Next.js 14 (Pages Router) · React 18 · TypeScript · Material UI 5 · Emotion · SCSS · Swiper

## Pages
| Route | Page |
|---|---|
| `/` | Home: trending, popular and top properties, an advertisement video, top agents |
| `/property` | Property list with filter |
| `/property/detail` | Property detail |
| `/agent` | Agents (placeholder) |
| `/community` | Community board |
| `/cs` | Customer support (placeholder) |

## Project structure
```
pages/                     # one file per route
libs/components/
  homepage/                # homepage sections and cards (Swiper carousels)
  property/                # PropertyCard, Filter
  layout/                  # LayoutHome, LayoutBasic (shared page wrappers)
  Top.tsx, Footer.tsx
scss/                      # global styles, per-page SCSS, MUI theme
```

## Run
```bash
yarn install
yarn dev   # http://localhost:3000
```

## Screenshots
<!-- TODO: add a screenshot of the homepage -->

## What I learned
Structuring a Next.js app into pages, shared layouts and reusable cards, and combining Material UI components with my own SCSS.

Backend: [nestar](https://github.com/husseinrakhmat/nestar)
