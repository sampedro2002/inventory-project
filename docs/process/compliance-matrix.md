# Matriz de cumplimiento

Cada requisito del enunciado, su implementación y dónde se evidencia. Las rutas usan la
estructura real: una app Next.js en la raíz con `src/`.

## Requisitos funcionales

| Requisito | Implementación | Ubicación | Evidencia |
|---|---|---|---|
| RF-01 Login/logout | Auth.js Credentials, sesión httpOnly | `src/lib/auth.ts`, `src/app/login` | E2E login/logout |
| RF-02 Roles | `ADMIN` y `OPERATOR`; `requireRole()` en servidor | `src/lib/authz.ts`, handlers | E2E 403 |
| RF-03 CRUD + movimientos | Category, Supplier, Product y Movement | `src/features/*`, `src/app/api/*` | CRUD en UI y API |
| RF-04 Validación | Zod + RHF / Formik, errores por campo y toast | `src/lib/schemas`, formularios | Tests de validación |
| RF-05 Búsqueda/filtros | `q`, categoría, stock bajo y paginación | `src/app/api/products/route.ts`, `/products` | Demo con 3 páginas |
| RF-06 Dashboard | Totales, valor, stock bajo, 7 días | `src/app/dashboard/page.tsx` | Captura SSR |
| RF-07 API + realtime | REST, GraphQL, webhook, gRPC, SOAP, WS | `src/app/api/*`, `services/*` | Eventos en vivo |
| RF-08 Responsive | Tailwind mobile-first | `src/components`, `src/app` | Capturas 360/768/1440 |
| RF-09 Persistencia | PostgreSQL + Prisma, migración y seed | `prisma/` | `prisma studio` |
| RF-10 Errores | Error boundaries, estados de Query, errores uniformes | `src/lib/api-error.ts`, `error.tsx` | Test de error sin stack |

## Unidad 1 — Ecosistema React

| Tecnología | Dónde |
|---|---|
| TanStack Query | `/products`: queries de productos/categorías y mutations con invalidación |
| Tailwind CSS | Estilos globales y componentes |
| Zustand | Filtros de productos y preferencia de tema (`src/stores`) |
| React Hook Form | Formularios de Producto y Movimiento |
| Formik | Formulario de Proveedor + `docs/design/forms-comparison.md` |
| Chakra UI | Demo aislada en `/lab/chakra` |
| Material UI | Demo aislada en `/lab/mui` (proveedores, tema propio) |

## Unidad 2 — Rendering

| Ruta | Estrategia | Evidencia |
|---|---|---|
| `/dashboard` | SSR | Hora distinta en cada request |
| `/about` | SSG | Hora fija del build |
| `/catalog` | ISR | `revalidate = 60` + tag `products` |
| `/products` | CSR | Fetch en el navegador |
| `/catalog-static` | Jamstack | HTML prebuild + API pública |

## Unidad 3 — Comunicación

| Mecanismo | Caso | Evidencia |
|---|---|---|
| REST | CRUD y movimientos | `openapi.yaml` |
| WebSocket | `stock.low`, `movement.created` | `websocket-events.md` |
| Webhook | Entrega de proveedor → movimiento IN | `webhook-supplier.md` |
| GraphQL | `inventorySummary`, `updateMinStock` | `schema.graphql` |
| gRPC | Valoración de inventario | `inventory.proto` |
| SOAP | `GetExchangeRate` | `exchange-rate.wsdl` |

## Unidad 4 — OWASP

`MON-01..08` implementados y probados según `docs/security/owasp-matrix.md`; revisión de
dependencias en `docs/security/vulnerability-review.md`.

## Unidad 5 — UI/UX

Wireframes y tokens en `docs/design/ui-ux.md`: mobile-first, modo oscuro persistente,
microinteracciones, accesibilidad AA e interfaz por IA en `/products`
(`docs/design/ai-interface.md`).

## Fuera de alcance

Almacenes, transferencias, auditoría persistida, notificaciones guardadas, exportaciones, KPIs
avanzados, tercer rol, monorepo, PWA y automatizaciones de CI (Dependabot, gitleaks, husky).
