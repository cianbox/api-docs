### Descripción:

Reemplaza las observaciones internas de un presupuesto vigente. Un texto vacío las borra.

### URL:

`https://cianbox.org/{cuenta}/api/v2/presupuestos/editar-observaciones?id={id}`

Con el método GET devuelve un ejemplo del cuerpo.

### Método: PUT

### Parámetros:
```json
{
    "observaciones": "Esta es una observación de prueba"
}
```

### Ejemplo:
```bash
curl -X PUT -H "Content-Type: application/json" -d '{"observaciones":"Llamar el lunes"}' \
'https://cianbox.org/micuenta/api/v2/presupuestos/editar-observaciones?id=321&access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```
### Respuesta:
```json
{
    "status": "ok",
    "module": "pv_presupuestos",
    "method": "PUT",
    "body": {
        "status": "ok",
        "description": "Las observaciones del presupuesto se actualizaron con éxito",
        "id": 321
    }
}
```
