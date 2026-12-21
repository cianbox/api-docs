### Descripción:

Crea un estado comercial de presupuestos. No se admiten dos estados vigentes con el mismo nombre (sin distinguir
mayúsculas).

### URL:

`https://cianbox.org/{cuenta}/api/v2/presupuestos/estados/alta`

### Método: POST

### Parámetros:
```json
{
    "estado": "En negociación"
}
```
`estado`: obligatorio, hasta 100 caracteres.

### Respuesta:
```json
{
    "status": "ok",
    "body": {
        "status": "ok",
        "description": "El estado se cargó con éxito",
        "id": 5
    }
}
```
