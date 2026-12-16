### Descripción:

Resuelve las percepciones automáticas de una venta utilizando la misma lógica funcional que hoy usa la interfaz de ventas. La respuesta devuelve `percepciones[]` listo para reutilizarse en `POST /api/v2/ventas/alta`.

### URL:

`https://cianbox.org/{cuenta}/api/v2/ventas/percepciones/preview`

### Método: POST

### Parámetros:
```json
{
    "fecha": "2026-04-01",
    "id_cliente": 257,
    "id_punto_venta": 1,
    "entrega": {"id_domicilio_entrega": 0},
    "productos": [
        {
            "id": 95,
            "cantidad": 1,
            "neto_uni": 16211,
            "alicuota": 21
        },
        {
            "id": 0,
            "tipo": "concepto_libre",
            "detalle": "Instalacion",
            "cantidad": 1,
            "neto_uni": 1000,
            "alicuota": 21
        }
    ]
}
```

### Ejemplo:
```bash
curl -X POST -H "Content-Type: application/json" \
-d '{
        "fecha": "2026-04-01",
        "id_cliente": 257,
        "id_punto_venta": 1,
        "productos": [
            {
                "id": 95,
                "cantidad": 1,
                "neto_uni": 16211,
                "alicuota": 21
            }
        ]
    }' \
'https://cianbox.org/micuenta/api/v2/ventas/percepciones/preview?access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```

### Respuesta:
```json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "micuenta",
    "module": "pv_ventas",
    "method": "POST",
    "body": {
        "status": "ok",
        "percepciones": [
            {
                "id_tipo_percepcion": 18,
                "id_regimen": 0,
                "id_impuesto": 3,
                "base_imponible": 17211,
                "monto": 516.33,
                "alicuota": 3
            }
        ]
    }
}
```

### Uso recomendado:

1. Consultar el preview.
2. Tomar el array `body.percepciones`.
3. Enviarlo sin cambios dentro de `percepciones[]` al endpoint `POST /api/v2/ventas/alta`.

### Notas:

- Si para el cliente/punto de venta no corresponde aplicar percepciones automáticas, la respuesta será `percepciones: []`.
- Este endpoint no crea ventas ni modifica datos comerciales.
- `neto_uni` es el precio unitario sin IVA ni tributos por producto, igual que en `POST /api/v2/ventas/alta`: es la
  base de las percepciones.
- Para facturar un pedido, envíe el mismo `origen` que en el alta, con `tipo: "pedido"` e `id_pedido`. En ese caso
  `id_cliente` puede omitirse; si se informa, debe coincidir con el cliente del pedido.
- `entrega.id_domicilio_entrega` es opcional. Si se omite o vale `0` y se informa un pedido, se usa el domicilio de
  entrega del pedido, como en el alta; si ese domicilio está dado de baja, el preview continúa sin domicilio de
  entrega. Un ID explícito tiene prioridad; si no es un entero mayor o igual a `0`, o si al evaluar AGIP no
  corresponde a un domicilio vigente del cliente, el preview devuelve el error `invalid_delivery_address`.
- Para AGIP, cuando el CUIT no figura en el padrón y la cuenta no tiene configurado excluir de la percepción a los
  CUIT fuera del padrón, se toma la primera localidad disponible del domicilio de entrega, el de facturación o el
  principal del cliente.
- Cuando falta esa localidad, el preview devuelve un aviso en `body.avisos` con `codigo: "agip_sin_localidad"`,
  `mensaje` y `alicuota: 0`, y no calcula la percepción AGIP.
- Si un padrón no se puede consultar, el preview devuelve un aviso en `body.avisos` con el código de la jurisdicción
  seguido de `_padron_unavailable` (`agip_padron_unavailable`, `arba_padron_unavailable`,
  `dgrtucuman_padron_unavailable` o `ater_padron_unavailable`) y `alicuota: 0`. Las demás percepciones se calculan
  normalmente. Puede reintentar el preview, agregar la percepción manualmente al alta o continuar sin esa percepción.
- `body.avisos` sólo se incluye cuando hay avisos. Reenvíe al alta únicamente las percepciones de `body.percepciones`.

Respuesta con aviso:

```json
{
    "status": "ok",
    "body": {
        "status": "ok",
        "percepciones": [],
        "avisos": [
            {
                "codigo": "arba_padron_unavailable",
                "mensaje": "No se pudo consultar el padrón de ARBA. Podés agregar la percepción manualmente o continuar sin ella.",
                "alicuota": 0
            }
        ]
    }
}
```
