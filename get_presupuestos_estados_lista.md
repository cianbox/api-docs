### Descripción:

Obtiene los estados comerciales de presupuestos de la cuenta (los que se eligen en "Cambiar estado").

### URL:

`https://cianbox.org/{cuenta}/api/v2/presupuestos/estados`

o

`https://cianbox.org/{cuenta}/api/v2/presupuestos/estados/lista`

### Método: GET

### Parámetros:

|Parámetro    |Requerido |Descripción |
|-------------|----------|------------|
|access_token |SI        |Token de acceso válido|
|id           |NO        |id del/los estados ej. 1 o 1,2|
|vigente      |NO        |`true` solo los vigentes, `false` solo los eliminados|
|fields       |NO        |Campos de **available_fields**: id, estado, orden, vigente|
|order        |NO        |name-asc, name-desc, id-asc (por defecto), id-desc, orden-asc|
|page, limit  |NO        |Paginado (máximo 200)|

Un presupuesto puede tener un estado eliminado (`vigente: false`) que tenía antes de la baja; para cambiarlo solo
se aceptan estados vigentes.

### Respuesta:
```json
{
    "status": "ok",
    "module": "pv_presupuestos",
    "method": "GET",
    "available_fields": ["id", "estado", "orden", "vigente"],
    "page": 1,
    "total_pages": 1,
    "body": [
        {"id": 1, "estado": "Pendiente", "orden": 0, "vigente": true},
        {"id": 2, "estado": "Confirmado", "orden": 1, "vigente": true}
    ]
}
```
