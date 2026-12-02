# CareLoop Frontend

React + TypeScript + Tailwind CSS dashboard for the CareLoop hospital staff care-coordination prototype.

## Prerequisites

- Node.js 18+
- CareLoop FastAPI backend running at `http://localhost:8000` (optional — includes a built-in Mock Mode toggle in the header if running standalone)

## Run Locally

```bash
npm install
npm run dev
```

Open `http://localhost:5173`. To point the UI at a different backend URL, set `VITE_API_URL` before running Vite.

## Scripts

- `npm run dev` — Start Vite development server on port 5173
- `npm run build` — Build production bundle into `dist/`
- `npm run lint` — Type-check with `tsc --noEmit`
- `npm test` — Run unit & API contract tests with `tsx --test`
