# Matriz OWASP (MON-01 .. MON-08)

Controles mínimos y cómo se verifican. Solo dos roles: `ADMIN` y `OPERATOR`.

| ID | Control | Implementación | Ubicación | Prueba |
|---|---|---|---|---|
| **MON-01** | Validación en servidor | Esquemas Zod en cada Route Handler, resolver GraphQL y webhook; rechazo de campos extra y cantidades ≤ 0 | `src/lib/schemas/*`, `src/app/api/**/route.ts` | Vitest: payload inválido → `400` sin escribir en BD |
| **MON-02** | Autenticación | Auth.js Credentials, bcrypt (12 rondas), cookie `httpOnly; SameSite=Lax; Secure` en producción, rate limit de 5 intentos/min en login | `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts` | Login inválido `401`; 6.º intento `429`; `passwordHash` nunca en respuestas |
| **MON-03** | Autorización en servidor | `requireRole("ADMIN")` en cada mutación de catálogo/usuarios; lectura para ambos roles; la UI solo oculta botones | `src/lib/authz.ts`, handlers | Playwright: OPERATOR `POST /api/products` y `GET /api/users` → `403` |
| **MON-04** | Inyección | Solo Prisma parametrizado; sin `$queryRawUnsafe`; React escapa por defecto; sin `dangerouslySetInnerHTML` | `src/lib/db.ts`, `prisma/` | Búsqueda con `' OR 1=1 --` y `<script>` se trata como texto |
| **MON-05** | Secretos | `.env` fuera de Git, `.env.example` sin valores reales; secretos solo en servidor (sin `NEXT_PUBLIC_`) | `.env.example`, `.gitignore`, `src/lib/env.ts` | `git ls-files` sin `.env`; bundle cliente sin `DATABASE_URL` ni `WEBHOOK_SECRET` |
| **MON-06** | Errores controlados | `apiError()` responde `{ error: { code, message, requestId } }`; log interno con `requestId`, sin stack al cliente; `error.tsx` y `global-error.tsx` | `src/lib/api-error.ts`, `src/app/error.tsx` | Test: error simulado → `500` genérico sin `stack` ni SQL |
| **MON-07** | CORS, CSRF y cookies | Origen permitido explícito en API y Socket.IO; cookies `SameSite`; Auth.js protege mutaciones y se verifica `Origin` en el webhook | `src/middleware.ts`, `services/realtime/src/index.ts`, `src/app/api/webhooks/supplier/route.ts` | `Origin: https://evil.example` bloqueado; webhook sin HMAC → `401` |
| **MON-08** | Dependencias | `pnpm audit --audit-level=high` documentado y ejecutado antes de entregar | `docs/security/vulnerability-review.md` | Salida de `pnpm audit` sin altas/críticas sin mitigar |

## Pruebas

1. **Unitarias/integración (Vitest)**: validación, formato de errores, firma HMAC y regla de
   stock insuficiente.
2. **E2E (Playwright)**: login, permisos 403 por rol, flujo de movimiento y alerta de stock bajo.
3. **Manual (local)**: cabeceras con `curl -I`, CORS desde un origen no permitido, cookie
   `httpOnly` en DevTools.

Solo se prueban entornos propios (`localhost`, Neon de desarrollo y previews del equipo).
