# Editar la ubicación de un producto o variante

`PUT https://cianbox.org/{cuenta}/api/v2/productos/ubicacion/editar?access_token={token}`

Actualiza el campo **Ubicación** y la fecha de modificación del ID indicado. Si enviás el ID de un producto padre, la edición se aplica solo al padre. Para editar una variante, enviá el ID propio de la variante.

## Autenticación

Enviá un `access_token` válido de una integración API v2. El producto o la variante debe tener un vínculo vigente con esa integración por su propio ID. Los tokens de B2B quedan excluidos de esta operación.

Las integraciones API Premium requieren el permiso `productos.ubicacion.editar`, que incluye `productos.consultar`. Las integraciones estándar pueden usar el endpoint según las condiciones de acceso de API v2.

## Solicitud

Enviá un objeto JSON con estos dos campos y el encabezado `Content-Type: application/json`.

| Campo | Requerido | Formato |
| --- | --- | --- |
| `id` | Sí | ID de Cianbox del producto o variante. Entero de 1 a 2147483647. También se acepta una cadena decimal, por ejemplo `"123"`, sin espacios ni ceros iniciales. |
| `ubicacion` | Sí | Cadena de texto de una sola línea. Enviá `""` para vaciar la ubicación. |

El texto admite hasta 65.535 bytes en UTF-8 y debe poder representarse en ISO-8859-1. Se aceptan tildes, ñ y comillas. Se rechazan emojis y caracteres de control, incluidos tabuladores y saltos de línea.

### Ejemplo de actualización

```bash
curl -X PUT \
  -H 'Content-Type: application/json' \
  -d '{"id":123,"ubicacion":"Depósito A - Estante 4"}' \
  'https://cianbox.org/micuenta/api/v2/productos/ubicacion/editar?access_token=TOKEN'
```

### Ejemplo para vaciar la ubicación de una variante

```bash
curl -X PUT \
  -H 'Content-Type: application/json' \
  -d '{"id":124,"ubicacion":""}' \
  'https://cianbox.org/micuenta/api/v2/productos/ubicacion/editar?access_token=TOKEN'
```

También se admite `POST` con el encabezado `X-HTTP-Method: PUT`. Un `GET` a la ruta de edición devuelve el ejemplo de solicitud en `request_example`.

## Respuesta exitosa

```json
{
  "status": "ok",
  "scheme": "https",
  "host": "cianbox.org",
  "account": "micuenta",
  "module": "pv_productos",
  "method": "PUT",
  "timestamp": "2026-12-14 10:30:00",
  "body": {
    "status": "ok",
    "description": "La ubicación del producto se actualizó correctamente.",
    "id": 123,
    "ubicacion": "Depósito A - Estante 4",
    "audit_status": "recorded",
    "notification_status": "not_required"
  }
}
```

`body.status: "ok"` confirma que se guardó la ubicación. `audit_status` indica si se confirmó el registro de auditoría (`recorded` o `unconfirmed`).

| `notification_status` | Significado |
| --- | --- |
| `not_required` | No había avisos que enviar. |
| `submitted` | El despachador aceptó el aviso para los webhooks configurados. |
| `unconfirmed` | El despacho del aviso quedó sin confirmar. |

Los estados de auditoría y notificación informan el resultado de esas operaciones después de guardar la ubicación. Para comprobar el valor persistido, consultá el producto por su ID.

## Consultar el valor guardado

```bash
curl 'https://cianbox.org/micuenta/api/v2/productos/lista?access_token=TOKEN&id=123&fields=id,updated,ubicacion'
```

Para confirmar una edición puntual, consultá el ID sin `updated_since`. En sincronizaciones incrementales, `updated_since` devuelve valores estrictamente posteriores al cursor y tiene precisión de segundos. Podés solapar el último segundo y procesar los resultados por ID. [Obtener productos](get_productos_lista.md)

## Errores

Para verificar el resultado de la edición, consultá `body.status` y, si indica `error`, leé `body.code` y `body.description`. Los rechazos de autenticación o autorización se informan como `status: "error"` y `message` en el nivel superior de la respuesta.

```json
{
  "status": "ok",
  "body": {
    "status": "error",
    "code": "missing_location",
    "description": "Falta el campo ubicacion. Envíe una cadena vacía para quitar la ubicación."
  }
}
```

| `body.code` | Causa |
| --- | --- |
| `invalid_request` | El cuerpo no es un objeto JSON válido o contiene campos adicionales. |
| `invalid_product_id` | Falta el ID, su tipo es inválido o está fuera del rango. |
| `missing_location` | Falta el campo `ubicacion`. |
| `invalid_location_type` | El campo `ubicacion` debe ser una cadena. |
| `location_too_long` | El texto supera los 65.535 bytes en UTF-8. |
| `invalid_location_encoding` | El texto tiene caracteres fuera de ISO-8859-1 o caracteres de control. |
| `product_not_available` | El ID no existe o carece de un vínculo vigente con la integración. |
| `method_not_allowed` | El método de escritura o el tipo de token no admite esta operación. |
| `product_validation_failed` | Ocurrió un error al verificar el producto. |
| `product_update_failed` | Ocurrió un error al guardar la ubicación. |
