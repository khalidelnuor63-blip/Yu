# Virtual Office, Phase 1

3D multi-floor building with room selection, camera transitions, floor switching, day/night, mouse + keyboard navigation. Rooms load from PostgreSQL via Prisma.

## Install
1. `npm install`
2. `cp .env.example .env` and set `DATABASE_URL` (PostgreSQL 14+)
3. `npx prisma db push && npm run db:seed`
4. `npm run dev` then open http://localhost:3000

## Deploy
Vercel or any Node host: set `DATABASE_URL` (Neon, Supabase, RDS), build command `npm run build`, run `npx prisma db push && npm run db:seed` once.

## Next phases
2. Six detailed offices (furniture, screens) 3. Auth + RBAC 4. Avatars, attendance 5. HR, accounting, CRM, legal, tasks, reports
