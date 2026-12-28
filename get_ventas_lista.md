### Descripción:

Obtiene una venta o lista de ventas. Este endpoint permite recuperar información detallada sobre las operaciones de venta, incluyendo datos del cliente, montos, detalles de productos, estado de la operación y sus pedidos y remitos de origen.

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
|id_cliente   |NO        |ID del cliente                                |
|cuit_emisor  |NO        |Número de CUIT del emisor. Se aceptan solo valores numéricos, sin puntos, guiones, etc. |
|numero_documento_venta  |NO        |Número de documento del receptor. Se aceptan solo valores numéricos, sin puntos, guiones, etc. |
|fecha_comprobante_desde |NO |Fecha mínima del comprobante (`YYYY-MM-DD`) |
|fecha_comprobante_hasta |NO |Fecha máxima del comprobante (`YYYY-MM-DD`) |
|fecha_desde  |NO        |Alias compatible de `fecha_comprobante_desde` |
|fecha_hasta  |NO        |Alias compatible de `fecha_comprobante_hasta` |
|fecha_carga_desde |NO   |Fecha mínima de carga (`YYYY-MM-DD`, desde `00:00:00`) |
|fecha_carga_hasta |NO   |Fecha máxima de carga (`YYYY-MM-DD`, hasta `23:59:59`) |
|vigente      |NO        |Filtrar por las ventas vigentes / no vigentes (`true` o `false`) |
|anulado      |NO        |Filtrar por las ventas anuladas / no anuladas (`true` o `false`) |
|limit        |NO        |Límite de ítems por petición, hasta 200       |
|page         |NO        |Página solicitada|
|fields       |NO        |Campos de **available_fields** separados por comas. Si se omite, se devuelven los campos habituales de la venta; `remitos`, `comprobantes_asociados` y `percepciones` requieren selección explícita. Ej.: `fields=id,remitos`. |
|order        |NO        |Ordena el listado, acepta los valores: create-date-asc, create-date-desc, id-asc, id-desc |

Si se informa un alias de fecha y también su nombre canónico, prevalece el nombre
canónico. Una fecha con formato inválido, o un rango con la fecha desde posterior
a la fecha hasta, devuelve un error con `code: "invalid_date"`.

### Tipos de respuesta

Varios valores numéricos se devuelven como texto,
incluidos `vigente`, `anulado`, `cta_cte`, `facturado`, `entregado` e `id_usuario`.
Los valores nulos conservan `null`. El `id` de la venta y las relaciones
`ids_pedidos` e `ids_remitos` se devuelven como enteros; los importes y los ceros
iniciales de punto de venta y número conservan su representación de texto.

### Relaciones documentales

- `ids_pedidos` contiene los pedidos de origen tanto para facturación directa como
  para el circuito pedido → remito → venta.
- `ids_remitos` contiene los remitos con una relación vigente hacia la venta.
- Ambos campos siempre se devuelven como arrays de enteros y pueden seleccionarse
  mediante `fields`.

Una venta puede agrupar más de un remito y, por lo tanto, más de un pedido.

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

### Datos para emitir una nota de crédito

Cada elemento de `detalles` incluye los datos con los que `POST /ventas/alta`
recompone el renglón:

| Propiedad | Tipo | Descripción |
| --- | --- | --- |
| `neto_uni` | Texto | Precio unitario sin IVA ni tributos por producto, con 6 decimales. Es el mismo criterio que `productos[].neto_uni` en el alta |
| `descuento` | Texto | Porcentaje de descuento (negativo) o recargo del renglón. Es informativo: `neto_uni` ya lo tiene aplicado |

El campo `percepciones` se incluye únicamente cuando se pide en `fields`.
Contiene las percepciones vigentes de la venta con el formato que recibe el alta,
o `[]` si no tiene:

```json
{
    "percepciones": [
        {
            "id_tipo_percepcion": 1,
            "id_regimen": 0,
            "id_impuesto": 2,
            "base_imponible": "2000.0000",
            "monto": "60.5500",
            "alicuota": "3.0275"
        }
    ]
}
```

Para acreditar una factura completa, consultala con
`fields=id,total,descuento,detalles,percepciones` y enviá en el alta:

- un producto por cada renglón con `id_detalle_combo = 0`, con `id` (el
  `id_producto` del renglón), `detalle`, `cantidad`, `neto_uni`, `alicuota`,
  `precio_unico`, `descuento` e `id_detalle_venta_origen` (el `id` del renglón);
- `percepciones`, tal como se recibió.

Los impuestos internos calculados por producto no se informan en `percepciones`:
el alta los vuelve a calcular con la configuración vigente. En los renglones con
precio único de comprobantes que no discriminan impuestos, `neto_uni` también se
obtiene con la configuración vigente de esos tributos.

Una venta con promociones aplicadas sólo admite una nota de crédito total, con
todos sus renglones y el mismo `descuento`, incluidos los que no son productos,
como «Descuento sobre la venta». Si además la venta tiene un descuento o recargo
global (campo `descuento` de la venta distinto de cero), la nota de crédito debe
emitirse desde Cianbox.

### Comprobantes asociados

Solicitá `fields=id,comprobantes_asociados` en `GET /ventas` o
`GET /ventas/lista`. El campo `comprobantes_asociados` se incluye únicamente
cuando se pide expresamente en `fields`.

El vínculo se resuelve en ambos sentidos. Para una factura, un tique o una
nota de pedido, la colección contiene las notas de crédito y débito asociadas,
incluidas las notas de crédito y débito de letra X emitidas sobre una nota de
pedido. Para una nota de crédito o de débito, contiene los comprobantes sobre
los que se emitió: facturas, tiques, notas de pedido o, si la nota se emitió
sobre otra nota, esa nota. Por ejemplo, una nota de crédito emitida sobre una
nota de débito aparece como `nota_credito` al consultar la nota de débito, y la
nota de débito aparece como `nota_debito` al consultar la nota de crédito.

`tipo` informa siempre el tipo del comprobante asociado, según el
`id_comprobante` de su talonario (ver `GET /api/v2/ventas/puntos_venta`):

| `tipo` | Comprobantes (`id_comprobante`) |
| --- | --- |
| `factura` | Factura (1), Factura de Crédito Electrónica MiPyMEs (29), Tique Factura (34) y FACTURA (42) |
| `tique` | Tique (4) |
| `nota_pedido` | Nota de Pedido (3) |
| `nota_credito` | Nota de Crédito (5), Nota de Crédito Electrónica MiPyMEs (31), Tique Nota de Crédito (32), Liq. de Compra Directa - Avícola - Ajuste monetario de Crédito (36) y Nota de Crédito (43), incluidas las de letra X |
| `nota_debito` | Nota de Débito (6), Aviso de Débito (26), Nota de Débito Electrónica MiPyMEs (30) y Tique Nota de Débito (33), incluidas las de letra X |

Los tipos 26, 36, 42 y 43 no se emiten como ventas habituales; si una venta los
tiene, se informan con el tipo de la tabla.

Un vínculo con un comprobante de otro tipo, por ejemplo Sin comprobante (8),
no se informa en ninguna de las dos ventas: si la venta no tiene otros
vínculos, `comprobantes_asociados` es `[]`.

| Propiedad | Tipo | Descripción |
| --- | --- | --- |
| `id` | Entero | ID de la venta asociada, consultable con el parámetro `id` del mismo endpoint |
| `tipo` | Texto | `factura`, `tique`, `nota_pedido`, `nota_credito` o `nota_debito` |
| `letra` | Texto o `null` | Letra del comprobante |
| `punto_venta` | Texto o `null` | Código del punto de venta, con ceros a la izquierda hasta un mínimo de 4 dígitos |
| `numero` | Texto o `null` | Número del comprobante, con ceros a la izquierda hasta un mínimo de 8 dígitos |

El punto de venta y el número conservan íntegros los valores de mayor
longitud. Si falta alguno de esos datos, su valor es `null`. Un punto de venta
o un número guardado como cero, por ejemplo un número aún pendiente de
asignación, también se devuelve como `null`.

La colección incluye los comprobantes con un vínculo vigente aunque alguno
de los comprobantes esté anulado o dado de baja. Los comprobantes aparecen sin
duplicados y se ordenan por `id` ascendente. Si no hay vínculos vigentes, el
campo se devuelve como `[]`.

El vínculo es documental. Su presencia por sí sola no indica si hubo una
anulación total ni informa el importe imputado.

Consulta de una factura asociada a una nota de crédito y a una nota de débito.

```bash
curl -X GET \
  'https://cianbox.org/micuenta/api/v2/ventas?access_token=CBX_AT-...&id=1001&fields=id,comprobantes_asociados'
```

```json
{
    "status": "ok",
    "body": [
        {
            "id": 1001,
            "comprobantes_asociados": [
                {"id": 1002, "tipo": "nota_credito", "letra": "A", "punto_venta": "0003", "numero": "00000456"},
                {"id": 1003, "tipo": "nota_debito", "letra": "A", "punto_venta": "0003", "numero": "00000078"}
            ]
        }
    ]
}
```

Consulta de las mismas notas con su factura asociada.

```bash
curl -X GET \
  'https://cianbox.org/micuenta/api/v2/ventas/lista?access_token=CBX_AT-...&id=1002,1003&order=id-asc&fields=id,comprobantes_asociados'
```

```json
{
    "status": "ok",
    "body": [
        {
            "id": 1002,
            "comprobantes_asociados": [
                {"id": 1001, "tipo": "factura", "letra": "A", "punto_venta": "0001", "numero": "00000123"}
            ]
        },
        {
            "id": 1003,
            "comprobantes_asociados": [
                {"id": 1001, "tipo": "factura", "letra": "A", "punto_venta": "0001", "numero": "00000123"}
            ]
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
    "scheme": "https",
    "host": "cianbox.org",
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
        "remitos",
        "comprobantes_asociados",
        "percepciones"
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
                    "id_detalle_combo": "0",
                    "detalle": " CUENTOS PARA DORMIR VOLUMEN 1",
                    "cantidad": "1.0000",
                    "alicuota": "1.2100",
                    "total": "6599.0000",
                    "precio_unico": "1",
                    "neto_uni": "5453.719008",
                    "descuento": "0.0000"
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

### Ejemplo con filtro por fecha y relaciones:

```bash
curl -X GET \
  'https://cianbox.org/micuenta/api/v2/ventas?access_token=CBX_AT-...&fecha_desde=2026-10-01&fecha_hasta=2026-10-31&fields=id,punto_venta,numero,ids_pedidos,ids_remitos'
```

Respuesta parcial:

```json
{
    "status": "ok",
    "body": [
        {
            "id": 1001,
            "punto_venta": "0001",
            "numero": "00000123",
            "ids_pedidos": [501],
            "ids_remitos": [301]
        }
    ]
}
```
