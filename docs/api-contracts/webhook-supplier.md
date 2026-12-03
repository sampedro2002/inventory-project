# Webhook de proveedor — entrega recibida

`POST /api/webhooks/supplier` recibe el aviso «pedido entregado» y registra un movimiento
`IN`, que suma stock al producto. La petición se autentica con HMAC-SHA256 y timestamp.

## Cabeceras

| Cabecera | Obligatoria | Contenido |
|---|---|---|
| `Content-Type` | sí | `application/json` |
| `X-Timestamp` | sí | Segundos Unix, p. ej. `1764687845` |
| `X-Signature` | sí | `sha256=<hex>` |
| `X-Event-Id` | no | Identificador del evento para deduplicar reintentos |

## Firma

Cadena firmada: `` `${timestamp}.${rawBody}` `` con `WEBHOOK_SECRET`.

```ts
import { createHmac, timingSafeEqual } from "node:crypto";

const expected = createHmac("sha256", process.env.WEBHOOK_SECRET!)
  .update(`${timestamp}.${rawBody}`)
  .digest("hex");

const received = signature.replace(/^sha256=/, "");
const valid =
  received.length === expected.length &&
  timingSafeEqual(Buffer.from(received, "hex"), Buffer.from(expected, "hex"));
```

Reglas:

1. Usar el **body crudo** (`await request.text()`), nunca el JSON reserializado.
2. Rechazar si `|ahora - timestamp| > 300 s` → `401 STALE_TIMESTAMP`.
3. Comparación en tiempo constante.
4. Sin firma válida → `401 INVALID_SIGNATURE`. No se registra nada.

## Payload

```json
{
  "supplierRuc": "0999999999001",
  "sku": "BEB-001",
  "quantity": 24,
  "reason": "Pedido entregado OC-1042",
  "occurredAt": "2026-12-02T15:00:00.000Z"
}
```

Validación Zod: `supplierRuc` 13 dígitos, `sku` 3–32, `quantity` entero 1–100000,
`reason` ≤ 200, `occurredAt` ISO opcional.

## Efecto

1. Busca `Product` por `sku` e incluye `supplier`; debe estar activo y su `supplier.ruc`
   coincidir con `supplierRuc` (si no, `404 PRODUCT_NOT_FOUND`).
2. En una transacción Prisma crea `Movement` `{ type: "IN", quantity, reason, productId,
   userId }` y suma `quantity` a `Product.stock`.
3. El `userId` es el usuario de sistema del seed (`system@stockflow.local`), porque el webhook
   no tiene sesión.
4. Emite `movement.created` y, si `stock < minStock`, `stock.low` por WebSocket.
5. Invalida la etiqueta ISR `products`.

## Respuestas

| Código | Caso | Cuerpo |
|---|---|---|
| `200` | Movimiento creado | `{ "received": true, "movementId": "...", "stock": 42 }` |
| `200` | `X-Event-Id` repetido (en memoria, 10 min) | `{ "received": true, "duplicate": true }` |
| `400` | JSON o Zod inválido | `{ "error": { "code": "VALIDATION_ERROR", ... } }` |
| `401` | Firma o timestamp inválido | `{ "error": { "code": "INVALID_SIGNATURE" } }` |
| `404` | SKU/RUC inexistente o inactivo | `{ "error": { "code": "NOT_FOUND" } }` |
| `500` | Error interno | `{ "error": { "code": "INTERNAL_ERROR", "requestId": "..." } }` |

## Ejemplo

```bash
BODY='{"supplierRuc":"0999999999001","sku":"BEB-001","quantity":24,"reason":"Entrega OC-1042"}'
TS=$(date +%s)
SIG=$(printf '%s.%s' "$TS" "$BODY" | openssl dgst -sha256 -hmac "$WEBHOOK_SECRET" -hex | sed 's/^.* //')

curl -X POST http://localhost:3000/api/webhooks/supplier \
  -H "Content-Type: application/json" \
  -H "X-Timestamp: $TS" \
  -H "X-Signature: sha256=$SIG" \
  -H "X-Event-Id: evt-1042" \
  -d "$BODY"
```

## Límites conocidos

- La deduplicación por `X-Event-Id` es en memoria: se pierde al reiniciar y no cubre varias
  instancias. No se persisten eventos (fuera de alcance).
- El secreto vive en `.env` (`WEBHOOK_SECRET`) y nunca se registra en logs.
- El handler valida `Content-Type`, tamaño máximo (16 KB) y responde siempre JSON.
