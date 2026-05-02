# Lavadero Vehicular

Proyecto full stack para gestión de lavadero vehicular.

## Backend

1. `cd backend`
2. `npm install`
3. `cp .env.example .env`
4. Ajusta `DATABASE_URL` en `backend/.env`
5. `npx prisma generate`
6. `npx prisma migrate dev --name init`
7. `npm run dev`

## Frontend

1. `cd frontend`
2. `npm install`
3. `npm run dev`

## Entorno

- Backend: Node.js + Express + Prisma + PostgreSQL
- Frontend: React + Vite + TypeScript + TailwindCSS
- Autenticación: JWT + refresh tokens
- Cache: React Query
- Gráficos: Recharts
