### Descripción:

Editar una etiqueta de clientes

### URL:

`https://cianbox.org/{cuenta}/api/v2/clientes/etiquetas/editar`

### Método: PUT

### Parámetros:

#### vía URL
|Parámetro    |Requerido |Descripción             |
|-------------|----------|------------------------|
|access_token |SI        |Token de acceso válido  |
|id           |SI        |id de la etiqueta a editar. También puede enviarse como `id` en el JSON; si se informa en ambos lugares, prevalece el de la URL |

#### vía JSON
``` json
{
    "etiqueta": "Mayoristas",
    "vigente": true
}
```

`etiqueta` y `vigente` son opcionales: lo que se omite conserva su valor actual.

- El nombre no puede quedar vacío, tiene hasta 100 caracteres y no puede repetir
  el de otra etiqueta (sin distinguir mayúsculas). Renombrar una etiqueta cambia
  cómo se ve en todos los clientes que la tienen.
- Deshabilitar una etiqueta (`"vigente": false`) no la quita de los clientes que
  ya la tienen, pero ya no se puede asignar a otros clientes. Se puede volver a
  habilitar con `"vigente": true`.

Si la etiqueta no existe, la respuesta trae `"code": "tag_not_found"`. Si el
nombre queda vacío, está repetido o es demasiado largo, la edición no se aplica y
la respuesta trae `"code": "invalid_tag"`.

### Ejemplo:
``` sh
curl -X PUT -H "Content-Type: application/json" \
-d '{ \
        "etiqueta": "Mayoristas"
    }' \
'https://cianbox.org/micuenta/api/v2/clientes/etiquetas/editar?id=7&access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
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
        "description": "Etiquetas: 0 nueva(s) y 1 editada(s)",
        "id": 7
    }
}
```
|Valor         |Descripción |
|--------------|------------|
|status        |Estado de la petición: **ok** o **error**|
|description   |Descripción de la petición|
|code          |Código del error, sólo cuando `status` es **error**|
|id            |ID de la etiqueta de clientes actualizada|
