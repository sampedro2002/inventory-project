# Guía del boilerplate (IP-17)

**Responsable:** Bruno Sampedro (DevOps/SRE) · **Decisiones:** ADR-0001, 0002, 0003, 0009, 0010
**Alcance:** `docs/planning/implementation-plan.md`

El boilerplate es el esqueleto vacío pero funcional: una app Next.js, Prisma con PostgreSQL en Docker,
carpetas de los servicios y CI. **No incluye lógica de negocio.** Cuando esté en `dev`, Esteban y Daniel
empiezan sus tareas.

Resultado:

```
inventory-project/
├── src/
│   ├── app/              # páginas y api/
│   ├── components/ui/    # shadcn/ui
│   ├── features/
│   ├── lib/              # db.ts, schemas/
│   └── stores/
├── prisma/schema.prisma
├── services/realtime/ · services/grpc/ · services/soap/
├── proto/
├── docs/  ·  .github/
├── docker-compose.yml
├── .env.example
└── package.json
```

## 0. Prerrequisitos
Node.js 22+, pnpm 10+ (`corepack enable`), Docker Desktop y Git.

## 1. Ramas

```bash
git switch main && git pull
git switch -c dev
git add docs .github && git commit -m "docs: IP-8 add analysis and design documentation"
git push -u origin dev
git switch -c feature/IP-17-boilerplate
```

## 2. Crear la app Next.js en la raíz

`create-next-app` exige una carpeta vacía, así que se crea en una temporal y se mueve:

```bash
pnpm create next-app@latest tmp-app --ts --tailwind --eslint --app --src-dir --import-alias "@/*" --use-pnpm
```

Mueve el contenido de `tmp-app/` a la raíz (sin pisar `docs/`, `.github/` ni `README.md`) y borra `tmp-app/`.
Después:

```bash
pnpm install
pnpm add -D tsx vitest
pnpm dlx shadcn@latest init
pnpm dlx shadcn@latest add button input label card
```

Crea las carpetas `src/features`, `src/lib/schemas`, `src/stores`, `services/realtime`, `services/grpc`,
`services/soap` y `proto` (con `.gitkeep` si quedan vacías).

`src/app/api/health/route.ts`:

```ts
export function GET() {
  return Response.json({ status: "ok" });
}
```

`src/app/page.tsx`: una portada mínima con el texto "Inventory Management System".

## 3. Prisma + PostgreSQL

```bash
pnpm add @prisma/client
pnpm add -D prisma
pnpm dlx prisma init --datasource-provider postgresql
```

Schema mínimo en `prisma/schema.prisma` (el completo lo hace Esteban en IP-36):

```prisma
enum Role {
  ADMIN
  OPERATOR
}

model User {
  id           String   @id @default(cuid())
  email        String   @unique
  name         String
  passwordHash String
  role         Role     @default(OPERATOR)
  createdAt    DateTime @default(now())
}
```

`src/lib/db.ts` (un solo cliente en desarrollo):

```ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const prisma = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

> Si tu versión de Prisma genera `prisma.config.ts` o un `output` propio para el cliente, respétalo y
> ajusta el import de `src/lib/db.ts` a esa ruta.

## 4. `docker-compose.yml`

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: inventory
      POSTGRES_PASSWORD: inventory
      POSTGRES_DB: inventory
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

Los servicios `realtime`, `grpc` y `soap` se agregan en sus tareas (IP-39, IP-42, IP-43).

## 5. Variables de entorno

`.env.example` (se versiona; `.env` no):

```dotenv
DATABASE_URL="postgresql://inventory:inventory@localhost:5432/inventory?schema=public"
AUTH_SECRET="cambia-esto"            # pnpm dlx auth secret
REALTIME_URL="http://localhost:4001"
SUPPLIER_WEBHOOK_SECRET="cambia-esto"
ALLOWED_ORIGINS="http://localhost:3000"
```

Comprueba que `.gitignore` contenga `.env*` y la excepción `!.env.example`.

## 6. Scripts en `package.json`

```json
"scripts": {
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "lint": "next lint",
  "typecheck": "tsc --noEmit",
  "test": "vitest run",
  "db:up": "docker compose up -d db",
  "db:migrate": "prisma migrate dev",
  "db:seed": "tsx prisma/seed.ts",
  "db:studio": "prisma studio"
}
```

> Si tu versión de Next.js ya no trae `next lint`, usa `"lint": "eslint ."`.
> Crea `prisma/seed.ts` con un `console.log("seed: IP-36")` y `tests/` con una prueba trivial
> (`expect(1 + 1).toBe(2)`) para que `pnpm test` pase desde el inicio.

## 7. CI (`.github/workflows/ci.yml`)

```yaml
name: CI
on:
  pull_request:
    branches: [dev, main]
  push:
    branches: [dev, main]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm prisma generate
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm test
      - run: pnpm build
        env:
          DATABASE_URL: postgresql://ci:ci@localhost:5432/ci
          AUTH_SECRET: ci-secret
```

> `pnpm/action-setup` necesita el campo `"packageManager"` en `package.json` (por ejemplo `"pnpm@10.12.1"`,
> la versión que muestre `pnpm -v`).

## 8. Verificar

```bash
cp .env.example .env
pnpm db:up
pnpm db:migrate        # nombre de la migración: init
pnpm lint && pnpm typecheck && pnpm test && pnpm build
pnpm dev               # http://localhost:3000 y /api/health
```

## 9. Commit, PR y protección de ramas

```bash
git add .
git commit -m "chore: IP-17 scaffold Next.js app with Prisma, Docker and CI"
git push -u origin feature/IP-17-boilerplate
```

1. PR `feature/IP-17-boilerplate` → `dev`; revisa Esteban o Daniel.
2. GitHub → Settings → Branches: en `main` y `dev` exigir PR con 1 aprobación y el check `CI / validate`.
3. Pasa IP-17 a Done. Desde aquí cada tarea se hace con
   `git switch dev && git pull && git switch -c feature/IP-<n>-slug`.

## Definition of done
- [ ] Un clon limpio levanta con los comandos del paso 8
- [ ] `/api/health` responde `{ "status": "ok" }`
- [ ] CI en verde en el PR
- [ ] `main` y `dev` protegidas
- [ ] Esteban y Daniel levantaron el proyecto en su máquina
