### Descripción:

Obtiene una venta o lista de ventas. Este endpoint permite recuperar información detallada sobre las operaciones de venta, incluyendo datos del cliente, montos, detalles de productos y estado de la operación.
### URL:

`https://cianbox.org/{cuenta}/api/v2/ventas`

o

`https://cianbox.org/{cuenta}/api/v2/ventas/lista`

### Método: GET

### Parámetros:

|Parámetro    |Requerido |Descripción                                   |
|-------------|----------|----------------------------------------------|
|access_token |SI        |Token de acceso válido                        |
|id           |NO        |id de/las ventas ej. 1566 o 143,188,19        |
|cuit_emisor  |NO        |Número de CUIT del emisor. Se aceptan solo valores numéricos, sin puntos, guiones, etc. |
|numero_documento_venta  |NO        |Número de documento del receptor. Se aceptan solo valores numéricos, sin puntos, guiones, etc. |
|vigente      |NO        |Filtrar por las ventas vigentes / no vigentes |
|anulado      |NO        |Filtrar por las ventas anuladas / no anuladas |
|limit        |NO        |Límite de ítems por petición                  |
|page         |NO        |Página solicitada|
|fields       |NO        |Campos de **available_fields** separados por comas. Si se omite, se devuelven los campos habituales de la venta; `remitos` requiere selección explícita. Ej.: `fields=id,remitos`. |
|order        |NO        |Ordena el listado, acepta los valores: create-date-asc, create-date-desc, id-asc, id-desc |

### Numeración de remitos asociados

Solicitar `fields=id,remitos` para obtener el punto de venta y número de los
remitos asociados a cada venta. El campo está disponible tanto en `/ventas`
como en `/ventas/lista` y sólo se incluye cuando se pide expresamente en `fields`.
Si se omite `fields`, la selección de campos por defecto se conserva.

Cada elemento de `remitos` contiene únicamente:

| Propiedad | Tipo | Descripción |
| --- | --- | --- |
| `id` | Entero | Identificador interno del remito |
| `punto_venta` | Texto o `null` | Código del punto de venta, con ceros a la izquierda y un mínimo de 4 dígitos; no es el ID del talonario |
| `numero` | Texto o `null` | Número del remito, con ceros a la izquierda y un mínimo de 8 dígitos |

Los valores de mayor longitud se conservan sin truncar. Los datos de numeración
nulos o vacíos se devuelven como `null`; no se excluye el remito por carecer de
numeración. Una venta sin remitos asociados devuelve `"remitos": []`.

La colección contiene los mismos IDs, sin duplicados y en el mismo orden que
`ids_remitos`: sólo relaciones vigentes, sin filtros adicionales por anulación
o baja del remito y sin recuperar relaciones históricas. Si una anulación o baja
desactiva la relación, ese remito deja de aparecer en ambos campos.
`ids_remitos` conserva su estructura de array de enteros y su comportamiento.

```bash
curl -X GET \
  'https://cianbox.org/micuenta/api/v2/ventas?access_token=CBX_AT-...&fields=id,ids_remitos,remitos'
```

Respuesta parcial con varios remitos, numeración incompleta y una venta sin remitos:

```json
{
    "status": "ok",
    "body": [
        {
            "id": 1001,
            "ids_remitos": [301, 302],
            "remitos": [
                {"id": 301, "punto_venta": "0003", "numero": "00000456"},
                {"id": 302, "punto_venta": "0003", "numero": null}
            ]
        },
        {
            "id": 1002,
            "ids_remitos": [],
            "remitos": []
        }
    ]
}
```

### Ejemplo:
```bash
curl -X GET 'https://cianbox.org/micuenta/api/v2/ventas?access_token=CBX_AT-...'
```
### Respuesta:


```json
{
    "status": "ok",
    "scheme": "http",
    "host": "cianbox.test",
    "account": "micuenta",
    "module": "pv_ventas",
    "method": "GET",
    "timestamp": "2024-10-21 15:20:59",
       "available_fields": [
        "id",
        "fecha_carga",
        "fecha",
        "id_usuario",
        "cliente",
        "cuit_emisor",
        "punto_venta",
        "numero",
        "observaciones",
        "exento",
        "gravado",
        "iva",
        "no_gravado",
        "total",
        "facturado",
        "entregado",
        "fecha_entrega",
        "cta_cte",
        "id_usuario_cargo",
        "detalles",
        "id_forma_entrega",
        "anulado",
        "descuento",
        "afip_errores",
        "id_forma_pago",
        "id_moneda",
        "cotizacion",
        "id_canal_venta",
        "id_tipo_documento",
        "numero_documento_venta",
        "url",
        "sucursal",
        "vigente",
        "ids_pedidos",
        "ids_remitos",
        "remitos"
    ],
    "body": [
        {
            "id": 20220,
            "fecha_carga": "2024-10-23 13:00:02",
            "fecha": "2024-10-23",
            "id_usuario": "2",
            "cliente": [
                {
                    "id": "1",
                    "nombre": "Juan Ignacio Innomindado",
                    "razon": "Juan Ignacio Innomindado"
                }
            ],
            "cuit_emisor": "99999999999",
            "punto_venta": "0003",
            "numero": "00009000",
            "observaciones": "",
            "exento": "0.0000",
            "gravado": "5453.7200",
            "iva": "1145.2800",
            "no_gravado": "0.0000",
            "total": "6599.0000",
            "facturado": "0",
            "entregado": "1",
            "fecha_entrega": "2024-10-23",
            "cta_cte": "0",
            "id_usuario_cargo": "0",
            "detalles": [
                {
                    "id": 1,
                    "id_producto": "34",
                    "detalle": " CUENTOS PARA DORMIR VOLUMEN 1",
                    "cantidad": "1.0000",
                    "alicuota": "1.2100",
                    "total": "6599.0000",
                    "precio_unico": "1"
                }
            ],
            "id_forma_entrega": "8",
            "anulado": "0",
            "descuento": "0.0000",
            "afip_errores": "",
            "id_forma_pago": "5",
            "id_moneda": "1",
            "cotizacion": "1.0000",
            "id_canal_venta": "5",
            "id_tipo_documento": "3",
            "numero_documento_venta": "99999999",
            "url": ["https://cianbox.org/bCswbVFP....RDJpYTc/res/f.php"],
            "sucursal": "Casa centrar",
            "vigente": "1",
            "ids_pedidos": [],
            "ids_remitos": []
        }
    ]
}
```
