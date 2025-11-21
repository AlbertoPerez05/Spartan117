# Spartan117

Backend del sitio web de videojuegos Spartan117.

## Tecnologías
- Node.js + Express
- PostgreSQL + Prisma
- JWT para autenticación
- Docker & docker-compose

## Estructura
- src/
  - controllers/
  - services/
  - routes/
  - middlewares/
  - db/
- prisma/
- .env

## Comenzar
1. Clonar repositorio
2. Instalar dependencias: `npm install`
3. Configurar `.env` con DATABASE_URL y JWT_SECRET
4. Ejecutar migraciones: `npx prisma migrate dev`
5. Levantar servidor: `npm run dev`
