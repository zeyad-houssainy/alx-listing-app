# ALX Listing App

A minimal Next.js + TypeScript project implementing an Airbnb-style listing page. The goal is to build a clean, reusable UI for displaying property listings while keeping components modular and well-typed.

## Project goals

- Build a reusable listing page (Airbnb clone-style) UI.
- Use Next.js and TypeScript for predictable types and good developer ergonomics.
- Keep components modular and documented so they can be reused across pages.

## Project structure

- `components/` — Reusable React components (buttons, cards, layout pieces) used across pages. Example files: `Button.tsx`, `Card.tsx`.
- `interfaces/` — TypeScript interfaces and types that describe data shapes used in the app (props, models).
- `constants/` — Application constants such as static lists, config values, labels, or small lookup objects.
- `pages/` — Next.js page routes (server-rendered/SSG/ISR pages). Entry points for the application.
- `public/assets/` — Static assets (icons, images) served directly by Next.js. Keep SVGs, images, and other media here.
- `styles/` — Global and Tailwind CSS configuration files (global styles, Tailwind config is at project root).

This structure keeps UI, types, and static data separated for clarity and easier maintenance.

## Prerequisites

- Node.js (16+ recommended)
- npm (comes with Node.js)

## Run locally

Open a terminal in the project root and run:

```powershell
# install dependencies
npm install

# start development server
npm run dev
```

By default Next.js will serve the app at http://localhost:3000. Open that URL in your browser.

Optional:

```powershell
# build for production
npm run build

# start production server
npm run start
```

## Notes

- This README is a lightweight guide to get the project running and to explain the main folders you'll work with. If you want, I can add more detailed developer notes, contribution guidelines, or automated checks (lint/tests) next.

---

Created for the ALX Listing App project.
