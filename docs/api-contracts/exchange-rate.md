# SOAP — `GetExchangeRate`

Servicio `services/soap` que devuelve el tipo de cambio para mostrar el precio de un producto
en otra moneda. La moneda base del inventario sigue siendo USD: SOAP es solo presentación.

## Contrato

| Dato | Valor |
|---|---|
| WSDL | `docs/api-contracts/exchange-rate.wsdl` |
| Endpoint | `http://localhost:4002/soap/exchange-rate` |
| SOAPAction | `http://inventory.local/soap/exchange-rate/GetExchangeRate` |
| Estilo | document/literal, SOAP 1.1 |

### Entrada
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:ex="http://inventory.local/soap/exchange-rate">
  <soapenv:Body>
    <ex:GetExchangeRateRequest>
      <ex:fromCurrency>USD</ex:fromCurrency>
      <ex:toCurrency>EUR</ex:toCurrency>
    </ex:GetExchangeRateRequest>
  </soapenv:Body>
</soapenv:Envelope>
```

### Salida correcta
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
  <soapenv:Body>
    <ex:GetExchangeRateResponse xmlns:ex="http://inventory.local/soap/exchange-rate">
      <ex:fromCurrency>USD</ex:fromCurrency>
      <ex:toCurrency>EUR</ex:toCurrency>
      <ex:rate>0.92</ex:rate>
      <ex:fetchedAt>2026-12-02T15:04:05.000Z</ex:fetchedAt>
    </ex:GetExchangeRateResponse>
  </soapenv:Body>
</soapenv:Envelope>
```

### Fault
```xml
<soapenv:Fault>
  <faultcode>soapenv:Client</faultcode>
  <faultstring>Moneda no soportada: GBP</faultstring>
  <detail>
    <ex:GetExchangeRateFault xmlns:ex="http://inventory.local/soap/exchange-rate">
      <ex:code>UNSUPPORTED_CURRENCY</ex:code>
      <ex:message>Solo se admiten USD, EUR y COP</ex:message>
    </ex:GetExchangeRateFault>
  </detail>
</soapenv:Fault>
```

## Uso en la app

1. La UI muestra el precio base en USD.
2. Al pulsar «Ver en EUR/COP», un Server Component o route interno llama al servicio SOAP con
   `fetch` (XML) y muestra `price × rate`.
3. Si el servicio no responde, se muestra el precio base y un aviso; nunca se bloquea la página.

## Reglas

- Monedas soportadas: `USD`, `EUR`, `COP`. Cualquier otra → fault `UNSUPPORTED_CURRENCY`.
- Tasas en `services/soap/src/rates.ts` (valores fijos de demo, sin API externa).
- `rate` con 4 decimales; `fetchedAt` en ISO 8601 UTC.
- CORS no aplica: el consumo ocurre en el servidor de Next.js.
- El servicio se levanta con `docker compose up soap` o `pnpm --filter soap dev`.
