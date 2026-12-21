### Descripción:

Cambia el estado comercial de un presupuesto y, opcionalmente, su factibilidad (como la ventana "Editar
estado" de Cianbox). La conversión (pedido, remito, venta) no se edita: sale de los comprobantes generados.

### URL:

`https://cianbox.org/{cuenta}/api/v2/presupuestos/editar-estado?id={id}`

Con el método GET devuelve un ejemplo del cuerpo.

### Método: PUT

### Parámetros:
```json
{
    "id_estado": 2,
    "factibilidad": 75
}
```
|Campo        |Requerido |Descripción |
|-------------|----------|------------|
|id_estado    |SI        |Estado vigente de [estados de presupuestos](get_presupuestos_estados_lista.md)|
|factibilidad |NO        |Número de 0 a 100|

El presupuesto tiene que existir y estar vigente.

### Ejemplo:
```bash
curl -X PUT -H "Content-Type: application/json" -d '{"id_estado":2}' \
'https://cianbox.org/micuenta/api/v2/presupuestos/editar-estado?id=321&access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```
### Respuesta:
```json
{
    "status": "ok",
    "module": "pv_presupuestos",
    "method": "PUT",
    "body": {
        "status": "ok",
        "description": "El estado del presupuesto se actualizó con éxito",
        "id": 321,
        "id_estado": 2,
        "estado": "Confirmado"
    }
}
```
