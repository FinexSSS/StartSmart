# StartSmart

A startup feasibility and resource-planning web app. Enter a budget and pick an industry, and it
works out the expenses, profit and break-even point, risks, funding options and a launch roadmap,
then exports a business plan.

**Status:** frontend prototype. All 20 modules from the project's SRS are built. Data is kept in
the browser (React state and `localStorage`) and sign-in is simulated; the backend plan is in
[`ProjectInstructions/BACKEND_INSTRUCTIONS.md`](ProjectInstructions/BACKEND_INSTRUCTIONS.md).

## Modules

| Area | Modules |
| --- | --- |
| Planning | Budget input, industry selection, feasibility calculator and result dashboard, profit estimation, expense breakdown, break-even analysis |
| Analysis | Risk assessment, SWOT analysis, startup recommendations, analytics |
| Resources and growth | Raw materials and resource requirements, influencer recommendations, marketing budget planner, funding recommendations, roadmap generator |
| Output and admin | Business plan export, admin dashboard (user management, full data CRUD, JSON export) |

Also included: a workshop for custom items shared across all modules, a three-tab profile page,
dark and light themes, and Three.js scenes on the landing page and dashboard.

## Tech stack

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Framer Motion, Recharts, React Three Fiber,
Supabase client, Vitest.

## Run locally

```bash
npm install
cp .env.example .env   # then fill in the values you need
npm run dev
npm test
```

A development admin login is available at `/dev-login`
(see [`ProjectInstructions/FRONTEND_README.md`](ProjectInstructions/FRONTEND_README.md)).

## About the API keys

Vite copies every `VITE_*` variable into the JavaScript sent to the browser. That is fine for the
Supabase URL and anon key, which are designed to be public (protected by row-level security), but
not for the AI keys (`VITE_OPENROUTER_API_KEY`, `VITE_GEMINI_API_KEY`): anyone who opens a deployed
build could read them. Use them only for local development; for a real deployment, move the AI
calls behind a server function (for example a Supabase Edge Function) that holds the key.

## Documentation

- [Frontend README](ProjectInstructions/FRONTEND_README.md): every module mapped to its route and
  component, project structure, design system, current limitations.
- [Backend instructions](ProjectInstructions/BACKEND_INSTRUCTIONS.md): database schemas, migration
  order and implementation plan.
