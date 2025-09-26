
# LecturePod Server — Phase 1 (JavaScript / ESM)

Pure **JavaScript** backend with Fastify + Prisma + Zod.

## Endpoints
- `POST /api/classes` → `{ title }` → `{ id, title, joinCode }`
- `POST /api/lectures` → `{ classId, title }` → `{ id, classId, title, status }`
- `GET  /api/lectures/:id` → lecture DTO

## Setup
```bash
unzip lecturepod-server-js-phase1.zip && cd lecturepod-server-js
npm i
cp .env.example .env
npx prisma generate
npx prisma migrate dev --name init
npm run dev
# http://localhost:8080/health
```

## Tests
```bash
npm test
```
