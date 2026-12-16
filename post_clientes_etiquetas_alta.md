### Descripción:

Crea una nueva etiqueta de clientes

### URL:

`https://cianbox.org/{cuenta}/api/v2/clientes/etiquetas/alta`

### Método: POST

### Parámetros:
```json
{
    "etiqueta": "Mayorista"
}
```

`etiqueta` es obligatorio, de hasta 100 caracteres, y no puede repetir el nombre
de otra etiqueta (sin distinguir mayúsculas). La etiqueta se crea habilitada. Si
el nombre falta, está repetido o es demasiado largo, la etiqueta no se crea y la
respuesta trae `"code": "invalid_tag"`.

### Ejemplo:
```bash
curl -X POST -H "Content-Type: application/json" \
-d '{ \
        "etiqueta": "Mayorista"
    }' \
'https://cianbox.org/micuenta/api/v2/clientes/etiquetas/alta?access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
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
        "description": "Etiquetas: 1 nueva(s) y 0 editada(s)",
        "id": 7
    }
}
```
|Valor         |Descripción |
|--------------|------------|
|status        |Estado de la petición: **ok** o **error**|
|description   |Descripción de la petición|
|code          |Código del error, sólo cuando `status` es **error**|
|id            |ID de la etiqueta de clientes|
