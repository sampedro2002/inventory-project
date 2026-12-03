# Architecture Decision Records — Inventory Management System

Formato: Contexto · Decisión · Alternativas · Consecuencias. Estado inicial: **Propuesto**; el equipo
los pasa a **Aceptado** en la retro del sprint 1. Cada ADR tiene su tarea en Jira (IP-18..IP-28).
Alcance de referencia: `docs/planning/implementation-plan.md`.

---

## ADR-0001 — Una app Next.js + módulos independientes en `services/` (IP-18)
- **Contexto**: es un mini proyecto de 3 personas. WebSocket necesita un proceso persistente que los
  Route Handlers de Next.js no ofrecen, y el enunciado permite gRPC y SOAP como módulos ejecutables independientes.
- **Decisión**: una sola app Next.js en la raíz (`src/`) con un único `package.json`. Tres módulos Node
  pequeños en `services/realtime`, `services/grpc` y `services/soap`, ejecutados con `tsx`.
- **Alternativas**: monorepo con pnpm workspaces y paquetes (más configuración sin beneficio a esta escala);
  todo dentro de Next.js (inviable para WebSocket y gRPC).
- **Consecuencias**: estructura simple de explicar en la defensa; `docker compose` levanta base de datos y servicios.

## ADR-0002 — Next.js App Router + TypeScript estricto (IP-19)
- **Contexto**: la Unidad 2 pide SSR/SSG/ISR/CSR/Jamstack y comparar App Router con Pages Router.
- **Decisión**: App Router (Server Components y Route Handlers) con `strict: true`. El equivalente en
  Pages Router (`getServerSideProps`, `getStaticProps`, `revalidate`) se documenta en `rendering-map.md`.
- **Alternativas**: Pages Router (modelo anterior); SPA con Vite (no cubre SSR ni ISR).
- **Consecuencias**: hay que marcar con `"use client"` los componentes interactivos.

## ADR-0003 — PostgreSQL + Prisma (IP-20)
- **Contexto**: RF-09 exige persistencia real y MON-04 prevención de inyección.
- **Decisión**: PostgreSQL 16 (Docker en local, Neon en la nube) con Prisma. Sin SQL crudo. Cada movimiento
  y su cambio de stock van en `prisma.$transaction`.
- **Alternativas**: Drizzle (más SQL manual); MongoDB (relaciones débiles para inventario).
- **Consecuencias**: migraciones versionadas y seed reproducible.

## ADR-0004 — Auth.js con credenciales y dos roles (IP-21)
- **Contexto**: RF-01, RF-02, MON-02 y MON-03; el enunciado pide al menos dos roles.
- **Decisión**: Auth.js (Credentials provider), contraseñas con bcrypt, sesión en cookie httpOnly/SameSite.
  Roles `ADMIN` (todo + usuarios) y `OPERATOR` (lectura + movimientos). Autorización con `requireRole()` en
  cada Route Handler, no solo ocultando botones.
- **Alternativas**: Clerk (servicio externo, menos evidencia propia); JWT manual (más riesgo).
- **Consecuencias**: cada endpoint de escritura tiene una prueba de 401/403.

## ADR-0005 — TanStack Query + Zustand (IP-22)
- **Contexto**: la Unidad 1 pide TanStack Query (2 queries, 1 mutation, estados, invalidación) y un store global.
- **Decisión**: TanStack Query para datos del servidor; Zustand para filtros de búsqueda (compartidos por
  barra de filtros, tabla y paginación) y tema claro/oscuro persistido.
- **Alternativas**: Redux Toolkit (más código); Context API (no es un store).
- **Consecuencias**: regla: los datos del servidor no se copian en Zustand.

## ADR-0006 — React Hook Form + Zod; Formik como comparación (IP-23)
- **Contexto**: se piden 2 formularios con RHF, 1 con Formik y una comparación; MON-01 exige validar en servidor.
- **Decisión**: RHF + `zodResolver` en Producto y Movimiento; Formik en Proveedor. Los esquemas Zod están en
  `src/lib/schemas` y los reutilizan los Route Handlers. Comparación en `docs/design/forms-comparison.md`.
- **Consecuencias**: una sola definición de reglas para cliente y servidor.

## ADR-0007 — Una ruta por estrategia de rendering (IP-24)
| Estrategia | Ruta | Cuándo se genera | Cómo se actualiza |
|---|---|---|---|
| SSR | `/dashboard` | En cada request | En cada request |
| SSG | `/about` | `next build` | Con un nuevo deploy |
| ISR | `/catalog` | Build y regeneración | `revalidate = 60` y `revalidateTag("products")` |
| CSR | `/products` | En el navegador | TanStack Query + invalidación |
| Jamstack | `/catalog-static` | Build (HTML estático) | Datos desde `GET /api/public/products` |
- **Consecuencias**: cada página muestra estrategia y hora de generación para la demo.

## ADR-0008 — Un caso real por mecanismo de comunicación (IP-25)
| Mecanismo | Caso | Ubicación |
|---|---|---|
| REST | CRUD de productos, categorías, proveedores, movimientos y usuarios | `src/app/api/*` |
| WebSocket | Alerta `stock.low` y refresco del dashboard | `services/realtime` |
| Webhook | Proveedor confirma entrega → movimiento `IN` (firma HMAC-SHA256 + timestamp) | `src/app/api/webhooks/supplier` |
| GraphQL | `inventorySummary` (query) y `updateMinStock` (mutation) | `src/app/api/graphql` |
| gRPC | `stock-service` pide precios a `pricing-service` (valoración) | `services/grpc`, `proto/inventory.proto` |
| SOAP | `GetExchangeRate` con WSDL, consumido para mostrar precio en otra moneda | `services/soap` |
- **Consecuencias**: ningún mecanismo duplica a otro, como pide el enunciado.

## ADR-0009 — Tailwind + shadcn/ui; Chakra y MUI en `/lab` (IP-26)
- **Decisión**: tokens en variables CSS de Tailwind y componentes shadcn/ui (accesibles, basados en Radix).
  Chakra UI en `/lab/chakra` y Material UI en `/lab/mui`, aislados del resto.
- **Consecuencias**: el núcleo usa una sola librería de UI; los demos quedan documentados como comparación.

## ADR-0010 — Pruebas con Vitest y Playwright; CI en GitHub Actions (IP-27)
- **Decisión**: Vitest para unitarias (esquemas, servicio de movimientos, firma del webhook) y Playwright para
  E2E (login, CRUD de producto, 403 de OPERATOR). GitHub Actions: lint → typecheck → test → build.
  Revisión de vulnerabilidades con `pnpm audit` (MON-08).
- **Alternativas**: Jest (más lento con TypeScript/ESM); Cypress (más pesado).

## ADR-0011 — Despliegue: Vercel + Neon, con respaldo en Docker Compose (IP-28)
- **Decisión**: la app web en Vercel y PostgreSQL en Neon; `services/realtime` en Render. gRPC y SOAP se
  demuestran en local por ser módulos independientes. `docker compose up` + `pnpm dev` reproduce todo en local.
- **Alternativas**: un VPS con todo en compose (más mantenimiento).
- **Consecuencias**: CORS y orígenes permitidos por variable de entorno (MON-07).
