# Job Applier Backend - Full ZIP

This is a full backend scaffold for the Job Applier project.

Quickstart (local):
1. Copy `.env.example` to `.env` and update secrets.
2. Install dependencies: `npm install`
3. Install Playwright browsers if you plan to use mapper/worker: `npx playwright install`
4. Start Postgres or use the JSON fallback (by leaving DATABASE_URL empty).
5. Run migrations if using Postgres: `psql < src/db/migrations/init.sql`
6. Start server: `npm run dev`

See src/ for code files.
