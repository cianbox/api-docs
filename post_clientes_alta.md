### Descripción:

Crea un nuevo cliente

### URL:

`https://cianbox.org/{cuenta}/api/v2/clientes/alta`

### Método: POST

### Parámetros:
```json
{
    "razon": "Cliente Demo",
    "condicion": "MT|RI|EXE|CF|RNI|NR|CE",
    "tipo_documento": "CUIT|CUIL|DNI|LE|LC|Pasaporte|CI Extranjera",
    "numero_documento": "20999999994",
    "telefono": "+54 343 12345656",
    "celular": "+54 343 123558877",
    "email": "cliente.demo@example.com",
    "domicilio": "Av. Ejemplo 1234",
    "localidad": "Ciudad Demo",
    "provincia": "Provincia Demo",
    "codigo_postal": 3116,
    "observaciones": "Observaciones sobre el cliente",
    "id_categoria": 3,
    "id_sucursal": 2,
    "ids_listas_precio": [0,1,5],
    "etiquetas": [7, 12]
}
```

`id_sucursal` es opcional. Si se informa, debe corresponder a una sucursal
existente y habilitada (si no, la respuesta trae `"code": "invalid_branch"`) y las
listas de precio deben estar habilitadas para esa sucursal. Si se omite o se envía
`0`, el cliente queda sin sucursal asignada y cada lista debe estar vigente y
habilitada en al menos una sucursal. La validación no depende de la sucursal
seleccionada por el usuario asociado al `access_token`. Si alguna lista no cumple
estas condiciones, el cliente no se crea y la respuesta trae
`"code": "invalid_price_lists_for_branch"` (con sucursal) o
`"code": "invalid_price_lists"` (sin sucursal).

`ids_listas_precio` es opcional y debe ser un array de IDs. Si se omite, el
cliente se crea sin listas de precio asignadas.

`etiquetas` es opcional: array de IDs (`[7, 12]`) o de objetos (`[{"id": 7}]`) del
catálogo de etiquetas de clientes (`GET /api/v2/clientes/etiquetas`). Cada
etiqueta debe existir y estar habilitada, y un cliente puede tener hasta 50
etiquetas; si alguna no es válida, el cliente no se crea y la respuesta trae
`"code": "invalid_tags"`. Si se omite, el cliente se crea sin etiquetas. Las
etiquetas son independientes de `id_categoria`.

### Ejemplo:
```bash
curl -X POST -H "Content-Type: application/json" \
-d '{ \
        "razon": "Cliente Demo", \
        "condicion": "MT", \
        "tipo_documento": "CUIT", \
        "numero_documento": "20999999994", \
        "telefono": "+54 343 12345656", \
        "celular": "+54 343 123558877", \
        "email": "cliente.demo@example.com", \
        "domicilio": "Av. Ejemplo 1234", \
        "localidad": "Ciudad Demo", \
        "provincia": "Provincia Demo", \
        "codigo_postal": 3116, \
        "observaciones": "Observaciones sobre el cliente", \
        "id_categoria": 3, \
        "id_sucursal": 2, \
        "ids_listas_precio": [0,1,5], \
        "etiquetas": [7, 12] \
    }' \
'https://cianbox.org/micuenta/api/v2/clientes/alta?access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```
### Respuesta:
```json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "micuenta",
    "module": "pv_clientes",
    "method": "POST",
    "body": {
        "status": "ok",
        "description": "El cliente Cliente Demo (1581) se cargó correctamente",
        "id": 1581
    }
}
```
|Valor         |Descripción |
|--------------|------------|
|status        |Estado de la petición: **ok** o **error**|
|description   |Descripción de la petición|
|id            |ID del cliente|
