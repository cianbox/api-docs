### Descripción:

Elimina un presupuesto (baja lógica, igual que desde Cianbox): deja de estar vigente junto con sus detalles. No se
puede eliminar un presupuesto ya convertido en pedido, remito o venta, ni uno ya eliminado.

### URL:

`https://cianbox.org/{cuenta}/api/v2/presupuestos/eliminar?id={id}`

### Método: DELETE

### Ejemplo:
```bash
curl -X DELETE 'https://cianbox.org/micuenta/api/v2/presupuestos/eliminar?id=321&access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```
### Respuesta:
```json
{
    "status": "ok",
    "module": "pv_presupuestos",
    "method": "DELETE",
    "body": {
        "status": "ok",
        "description": "El presupuesto se eliminó correctamente",
        "id": 321
    }
}
```
Errores posibles en `body.description`: "El presupuesto no existe", "No se puede eliminar el presupuesto porque
ya fue eliminado con anterioridad" y "No se puede eliminar el presupuesto porque ya fue convertido (Pedido)".
