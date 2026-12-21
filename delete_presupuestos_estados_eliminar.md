### Descripción:

Da de baja un estado comercial de presupuestos. Los presupuestos que lo tienen lo conservan, pero ya no se puede
asignar.

### URL:

`https://cianbox.org/{cuenta}/api/v2/presupuestos/estados/eliminar?id={id}`

o

`https://cianbox.org/{cuenta}/api/v2/presupuestos/estados?id={id}`

### Método: DELETE

### Respuesta:
```json
{
    "status": "ok",
    "body": {
        "status": "ok",
        "description": "El estado se eliminó con éxito",
        "id": 5
    }
}
```
