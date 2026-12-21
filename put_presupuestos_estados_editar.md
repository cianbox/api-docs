### Descripción:

Renombra un estado comercial de presupuestos. Los presupuestos que lo tienen pasan a mostrar el nombre nuevo.
Un estado eliminado no se puede renombrar.

### URL:

`https://cianbox.org/{cuenta}/api/v2/presupuestos/estados/editar?id={id}`

### Método: PUT

### Parámetros:
```json
{
    "estado": "Aprobado por el cliente"
}
```

### Respuesta:
```json
{
    "status": "ok",
    "body": {
        "status": "ok",
        "description": "El estado se actualizó con éxito",
        "id": 5
    }
}
```
