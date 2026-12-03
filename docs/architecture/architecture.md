# Architecture (C4: context and containers)

Jira: [IP-10](https://brunosapedro123.atlassian.net/browse/IP-10) · Confluence: *1. Architecture > 1.2 C4 architecture*
Related: ADR-0001 (one Next.js app + `services/`), ADR-0002 (App Router), ADR-0003 (PostgreSQL + Prisma),
ADR-0004 (Auth.js, ADMIN / OPERATOR), ADR-0007 (rendering), ADR-0008 (communication mechanisms),
ADR-0011 (deploy), `docs/architecture/data-model.md` (IP-9), `docs/api-contracts/` (IP-11).

InventoryWeb is a small inventory system: products, categories, suppliers, stock movements (IN/OUT)
and users with two roles. It is **one Next.js app** plus **three small independent services** that
exist to show the communication mechanisms of Unit 3.

## 1. Level 1: System context

Who uses the system and which outside systems talk to it.

```mermaid
flowchart TB
    admin["ADMIN<br/>Manages products, categories,<br/>suppliers, users and stock"]
    operator["OPERATOR<br/>Views inventory and<br/>registers stock movements"]
    visitor["Public visitor<br/>Browses the public catalog"]
    supplier["Supplier system<br/>(external)<br/>Confirms deliveries by webhook"]

    system["InventoryWeb<br/>Web app to control stock,<br/>movements and low-stock alerts"]

    admin -->|"Uses (HTTPS, browser)"| system
    operator -->|"Uses (HTTPS, browser)"| system
    visitor -->|"Reads /catalog and /catalog-static"| system
    supplier -->|"POST /api/webhooks/supplier<br/>(HMAC-SHA256 signed)"| system
```

| Actor | What they do | Access |
| --- | --- | --- |
| ADMIN | Full CRUD on products, categories, suppliers and users; registers movements; changes `minStock` | Login (Auth.js credentials) |
| OPERATOR | Views inventory and history; registers IN/OUT movements | Login; no user management, no deletes |
| Public visitor | Reads the public catalog (only active products, public fields) | No login |
| Supplier system | Sends `delivery.confirmed`; the app creates an IN movement | Signed webhook, no session |

## 2. Level 2: Containers

What runs, where, and how the parts talk to each other.

```mermaid
flowchart LR
    browser["Browser<br/>React UI: Client Components,<br/>TanStack Query, Zustand"]
    supplier["Supplier system"]

    subgraph app["Next.js app (Node.js) - Vercel / Docker"]
        pages["Pages (App Router)<br/>Server Components:<br/>SSR / SSG / ISR / Jamstack"]
        api["Route Handlers<br/>/api/* REST, /api/graphql,<br/>/api/webhooks/supplier, /api/public/*"]
        auth["Auth.js<br/>session cookie,<br/>roles ADMIN / OPERATOR"]
        prisma["Prisma Client<br/>src/lib/db"]
    end

    db[("PostgreSQL 16<br/>5 tables: User, Category,<br/>Supplier, Product, Movement")]

    subgraph services["Independent modules (services/)"]
        rt["realtime<br/>Socket.IO :4001<br/>movement.created, stock.low"]
        grpc["grpc<br/>stock-service → pricing-service<br/>proto/inventory.proto"]
        soap["soap<br/>ExchangeRateService :4003<br/>WSDL GetExchangeRate"]
    end

    browser -->|"HTTPS: HTML, RSC, JSON"| pages
    browser -->|"HTTPS JSON / GraphQL"| api
    browser <-->|"WebSocket (session checked)"| rt
    supplier -->|"HTTPS webhook (HMAC)"| api
    pages --> prisma
    api --> auth
    api --> prisma
    prisma -->|"SQL (TCP 5432)"| db
    api -->|"HTTP POST after DB commit<br/>(REALTIME_INTERNAL_SECRET)"| rt
    api -->|"SOAP/XML"| soap
    grpc -.->|"gRPC demo<br/>(own process)"| grpc
```

| Container | Technology | Responsibility | Code |
| --- | --- | --- | --- |
| Browser UI | React 19, TanStack Query, Zustand, Tailwind + shadcn/ui | Screens, forms, client cache, theme | `src/features/*`, `src/components/*`, `src/stores/*` |
| Next.js pages | App Router, Server Components | Render routes with the strategy of ADR-0007 | `src/app/**/page.tsx` |
| Route Handlers | Next.js `route.ts`, Zod | REST CRUD, movements, GraphQL, webhook, public catalog, health; validate with Zod (ADR-0006) and authorize by role | `src/app/api/**` |
| Auth | Auth.js (credentials) | Login, session cookie, role in the session | `src/auth.ts` |
| Data access | Prisma | All SQL; stock change and movement insert in one transaction | `src/lib/db`, `prisma/schema.prisma` |
| Database | PostgreSQL 16 (Neon in the cloud, Docker locally) | Persistent data | `docker-compose.yml` |
| realtime | Node.js + Socket.IO, port 4001 | Pushes `movement.created` and `stock.low` to logged-in browsers | `services/realtime` |
| grpc | Node.js + `@grpc/grpc-js` | stock-service asks pricing-service for a price (demo) | `services/grpc`, `proto/` |
| soap | Node.js + `soap`, port 4003 | `GetExchangeRate` with WSDL (simulated rates) | `services/soap` |

### Key flows

**Register a stock movement (OUT)**

```mermaid
sequenceDiagram
    actor U as OPERATOR
    participant B as Browser (movement form)
    participant A as Route Handler POST /api/movements
    participant D as PostgreSQL
    participant R as realtime :4001
    participant O as Other browsers

    U->>B: Fill product, OUT, quantity
    B->>B: Zod validation (client)
    B->>A: POST JSON (session cookie)
    A->>A: Auth + role + Zod (server)
    A->>D: Transaction: decrement stock if stock >= qty, insert Movement
    D-->>A: Commit OK (or 409 insufficient stock)
    A->>R: movement.created (+ stock.low if stock went from above minStock to minStock or below)
    A-->>B: 201 Movement
    B->>B: invalidate products, movements, dashboard
    R-->>O: Events to connected clients
    O->>O: Toast + invalidate queries
```

**Edit a product → catalog updated without deploy (ISR)**: `PATCH /api/products/{id}` saves with
Prisma, then calls `revalidateTag("products")`; the next visit to `/catalog` gets fresh HTML. See
[rendering-map.md](rendering-map.md).

## 3. Requirements traceability (IP-8)

Built from the final requirements of IP-8 (Jira: Done; Confluence *5.1 Functional requirements and
acceptance criteria*; file `docs/requirements/requirements.md`, reviewed by Bruno and Daniel).

| RF | Requirement | Where it lives in the architecture |
| --- | --- | --- |
| RF-01 | Sign in and out securely | Auth.js (credentials, session cookie). Valid login opens `/dashboard`; invalid login shows a generic error; after sign-out the same browser gets 401 from protected endpoints (session cookie removed and checked on the server) |
| RF-02 | Permissions by role | Role check in every Route Handler (ADMIN vs OPERATOR), 403 without changing data |
| RF-03 | CRUD of products, categories and suppliers | Route Handlers `/api/products`, `/api/categories`, `/api/suppliers` + Prisma; 409 for referenced records |
| RF-04 | Validated forms with feedback | RHF / Formik + Zod in the browser, same Zod schemas in Route Handlers (400) (ADR-0006) |
| RF-05 | Search and filter inventory | `GET /api/products?q&categoryId&lowStock&page` + filters store (ADR-0005) |
| RF-06 | Dashboard summary | `/dashboard` (SSR) and GraphQL `inventorySummary` |
| RF-07 | Updated stock and alerts | `/products` loads inventory from the REST API (`GET /api/products`). After a movement commits, the API notifies the realtime service: `movement.created` goes to the other sessions, which refetch from the API (they never trust the event as data). `stock.low` is sent only when stock crosses the threshold: it was above `minStock` before the movement and is at or below it after |
| RF-08 | Usable on any screen | Mobile-first Design System (ADR-0009), checked at 360, 768 and 1280 px |
| RF-09 | Data survives restarts | PostgreSQL (Docker volume locally, Neon in the cloud) |
| RF-10 | Understandable errors | `{ error, requestId }` responses, error and retry states in TanStack Query |

Permission summary (from IP-8): both roles sign in, see the dashboard, read and search everything and
register IN/OUT movements. Only ADMIN creates, edits or deletes products, categories, suppliers and
users, and runs `updateMinStock`. Nobody edits or deletes movement history. The public catalog needs
no login.

## 4. Deployment view

| Environment | Next.js app | Database | realtime / grpc / soap |
| --- | --- | --- | --- |
| Local / plan B | `docker compose up` (or `next dev`) | PostgreSQL container | Containers in the same `docker-compose.yml` |
| Cloud (ADR-0011) | Vercel | Neon (managed PostgreSQL) | Not on Vercel (it does not keep WebSocket or long-running processes). For the demo they run with Docker Compose; the hosting for realtime is an open point of ADR-0011 |

## 5. Security notes (summary)

- Every `/api/*` route except `/api/health`, `/api/public/products` and the signed webhook needs a session.
- Role checks on the server for every write (ADMIN vs OPERATOR), never only in the UI.
- Zod validation on the server (MON-01); 400 / 401 / 403 / 404 / 409 with `{ error, requestId }`.
- Events are emitted only after the database commit; the internal call to realtime uses a shared secret.
- No secrets in Git; only `.env.example`.

## 6. Open points

- Where realtime, grpc and soap run in the cloud (ADR-0011).
- IP-8 notes that comparison with the separate implementation plan is still pending; if it changes scope, update section 3.
- gRPC port and how the demo is started (IP-42).
