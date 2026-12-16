### Descripción:

Obtiene una etiqueta de clientes o la lista de etiquetas de clientes

### URL:

`https://cianbox.org/{cuenta}/api/v2/clientes/etiquetas`

o

`https://cianbox.org/{cuenta}/api/v2/clientes/etiquetas/lista`

### Método: GET

### Parámetros:

|Parámetro    |Requerido |Descripción                                   |
|-------------|----------|----------------------------------------------|
|access_token |SI        |Token de acceso válido                        |
|id           |NO        |id de la/las etiquetas ej. 7 o 7,12,19        |
|page         |NO        |Página solicitada                             |
|limit        |NO        |Límite de ítems por petición (máximo 200)     |
|fields       |NO        |Cualquiera de los listados en **available_fields** separados por comas, valor predeterminado: todos los campos. ej. &fields=id,etiqueta|
|order        |NO        |Ordena el listado, acepta los valores: name-asc, name-desc, id-asc, id-desc. Valor predeterminado: id-asc|


### Ejemplo:
```bash
curl -X GET 'https://cianbox.org/micuenta/api/v2/clientes/etiquetas?access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```
### Respuesta:

```json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "micuenta",
    "module": "pv_clientes",
    "method": "GET",
    "available_fields": [
        "id",
        "etiqueta",
        "vigente"
    ],
    "page": 1,
    "total_pages": 1,
    "body": [
        {
            "id": 7,
            "etiqueta": "Mayorista",
            "vigente": true
        },
        {
            "id": 12,
            "etiqueta": "Servicio técnico",
            "vigente": true
        }
    ]
}
```

### Aclaraciones:

El listado incluye las etiquetas habilitadas y las deshabilitadas; `vigente` indica
si la etiqueta se puede asignar a clientes.

Las etiquetas se asignan a los clientes con el campo `etiquetas` de
`POST /api/v2/clientes/alta` y `PUT /api/v2/clientes/editar`, y se leen en
`GET /api/v2/clientes`. Un cliente puede tener varias etiquetas y son
independientes de su categoría (`id_categoria`).
