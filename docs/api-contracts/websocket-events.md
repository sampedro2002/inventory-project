# Eventos WebSocket

`services/realtime` (Socket.IO, puerto `4001`) difunde los cambios de inventario. El navegador
solo escucha; no envía comandos.

## Conexión

```ts
import { io } from "socket.io-client";

const socket = io("http://localhost:4001", {
  transports: ["websocket"],
  withCredentials: false,
});
```

- CORS limitado a `APP_ORIGIN` (`http://localhost:3000` en desarrollo).
- Cada cliente entra a la sala `inventory` al conectar.
- Reconexión automática de Socket.IO (backoff); al reconectar se refresca el dashboard.
- El canal no transporta datos sensibles (solo SKU, nombre, cantidades y stock).

## Eventos

### `stock.low`

Se emite cuando un movimiento deja `stock < minStock`.

```json
{
  "productId": "clx1a2b3c",
  "sku": "BEB-001",
  "name": "Agua 500 ml",
  "stock": 8,
  "minStock": 10,
  "at": "2026-12-02T15:04:05.000Z"
}
```

### `movement.created`

Se emite después de cada movimiento confirmado.

```json
{
  "movementId": "clx9z8y7x",
  "productId": "clx1a2b3c",
  "sku": "BEB-001",
  "name": "Agua 500 ml",
  "type": "OUT",
  "quantity": 4,
  "stockAfter": 8,
  "at": "2026-12-02T15:04:05.000Z"
}
```

## Quién emite

Los Route Handlers no comparten proceso con Socket.IO. Tras la transacción, la API llama al
endpoint interno del servicio:

```
POST http://localhost:4001/internal/emit
X-Internal-Token: <REALTIME_TOKEN>
{ "event": "movement.created", "payload": { ... } }
```

`services/realtime` valida el token, emite a la sala `inventory` y responde `204`. Ese endpoint
no se expone al navegador.

## Uso en el cliente

```tsx
useEffect(() => {
  const onLowStock = (e: StockLowEvent) => {
    toast.warning(`Stock bajo: ${e.name} (${e.stock}/${e.minStock})`);
    queryClient.invalidateQueries({ queryKey: ["products"] });
    queryClient.invalidateQueries({ queryKey: ["dashboard"] });
  };
  socket.on("stock.low", onLowStock);
  socket.on("movement.created", () => {
    queryClient.invalidateQueries({ queryKey: ["dashboard"] });
  });
  return () => {
    socket.off("stock.low", onLowStock);
    socket.off("movement.created");
  };
}, [queryClient]);
```

## Reglas

- Orden: primero `movement.created`, luego `stock.low` si corresponde.
- El evento se emite **después** del commit; si el emit falla, el movimiento sigue siendo válido
  y el dashboard se corrige en el siguiente request SSR.
- Los eventos no se persisten (fuera de alcance); un cliente desconectado no recibe historial.
- En producción, `services/realtime` se despliega aparte y `REALTIME_URL` apunta a su host.
