# Twinish — Frontend

TanStack Start (React 19, TanStack Router, TanStack Query, Tailwind CSS v4) web app deployed to Cloudflare Workers.

For the full project overview, architecture, and backend setup, see the root [`README.md`](../README.md).

## Commands

```bash
npm install        # install dependencies (CI uses `npm ci`)
npm run dev        # start Vite dev server
npm run build      # production build
npm run preview    # preview production build locally
npm run lint       # ESLint
npm run format     # Prettier
npx tsc --noEmit   # typecheck
```

## Environment

Copy `.env.example` to `.env` if you need to override the backend API URL:

```env
VITE_API_URL=http://localhost:8000
```
