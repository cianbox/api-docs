### Descripción:

Editar un cliente

### URL:

`https://cianbox.org/{cuenta}/api/v2/clientes/editar`

### Método: PUT

### Parámetros:

#### vía URL
|Parámetro    |Requerido |Descripción             |
|-------------|----------|------------------------|
|access_token |SI        |Token de acceso válido  |
|id           |SI        |id del cliente a editar. También puede enviarse como `id` en el JSON; si se informa en ambos lugares, prevalece el de la URL |

#### vía JSON
``` json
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
    "id_vendedor": 4,
    "ids_listas_precio": [0,1,5],
    "etiquetas": [7, 12]
}
```

Los campos enviados se actualizan y los campos omitidos conservan su valor actual.
`ids_listas_precio` debe ser un array: un array vacío (`[]`) quita todas las listas
del cliente y omitir el campo conserva las listas existentes.

Al modificar las listas, la API las valida contra la sucursal guardada en el
cliente. Si el cliente no tiene una sucursal asignada, cada lista debe estar
vigente y habilitada en al menos una sucursal. La sucursal seleccionada por el
usuario asociado al `access_token` no interviene en esta validación.

`etiquetas` es opcional y reemplaza el conjunto completo de etiquetas del cliente.
Acepta un array de IDs (`[7, 12]`) o de objetos (`[{"id": 7}, {"id": 12}]`) del
catálogo de etiquetas de clientes (`GET /api/v2/clientes/etiquetas`). Un array
vacío (`[]`) quita todas las etiquetas y omitir el campo conserva las existentes.
Las etiquetas nuevas para el cliente deben existir y estar habilitadas; las que el
cliente ya tenía se conservan aunque se hayan deshabilitado. Un cliente puede
tener hasta 50 etiquetas. Si alguna no es válida, la edición no se aplica y la
respuesta trae `"code": "invalid_tags"`. Las etiquetas no modifican
`id_categoria`.

### Ejemplo:
``` sh
curl -X PUT -H "Content-Type: application/json" \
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
        "id_vendedor": 4, \
        "ids_listas_precio": [0,1,5], \
        "etiquetas": [7, 12] \
    }' \
'https://cianbox.org/micuenta/api/v2/clientes/editar?id=713&access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```

### Respuesta:
``` json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "micuenta",
    "module": "pv_clientes",
    "method": "PUT",
    "body": {
        "status": "ok",
        "description": "El cliente Cliente Demo (713) se actualizó correctamente",
        "id": 713
    }
}
```
|Valor         |Descripción |
|--------------|------------|
|status        |Estado de la petición: **ok** o **error**|
|description   |Descripción de la petición|
|id            |ID del cliente actualizado|

El `status` de la operación se informa en `body.status`, siguiendo el formato general
de la API v2. El `status` exterior corresponde al procesamiento del envelope de la API.
