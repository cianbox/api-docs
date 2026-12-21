### Descripción:

Obtiene un presupuesto o lista de presupuestos

### URL:

`https://cianbox.org/{cuenta}/api/v2/presupuestos`

o

`https://cianbox.org/{cuenta}/api/v2/presupuestos/lista`

### Método: GET

### Parámetros:

|Parámetro     |Requerido |Descripción                                   |
|--------------|----------|----------------------------------------------|
|access_token  |SI        |Token de acceso válido                        |
|id            |NO        |id del/los presupuestos ej. 1566 o 143,188,19 |
|id_estado     |NO        |Estado comercial, uno o varios. `0` trae los presupuestos sin estado del catálogo|
|conversion    |NO        |`sin_convertir`, `pedido`, `remitido` o `vendido`, uno o varios separados por coma|
|id_cliente    |NO        |Cliente, uno o varios                         |
|vigente       |NO        |`true` solo los vigentes, `false` solo los eliminados. Si se omite, trae ambos|
|updated_since |NO        |Solo los modificados después de esa fecha. Formatos aceptados: AAAA-MM-DD o AAAA-MM-DD HH:MM:SS|
|referencia    |NO        |Solo los presupuestos con esa `referencia` exacta (el texto visible del presupuesto)|
|referencia_externa|NO    |Solo los presupuestos con esa referencia externa (la del alta por API). Varias separadas por coma; si una contiene comas, usá `referencia_externa[]=...`|
|page          |NO        |Página solicitada                             |
|limit         |NO        |Límite de ítems por petición (máximo 200)     |
|fields        |NO        |Campos de **available_fields**, separados por comas. Si se omite, se devuelven todos. Ej. `&fields=id,numero,estado,conversion`|
|order         |NO        |Ordena el listado, acepta los valores: create-date-asc, create-date-desc, modified-date-asc, modified-date-desc, id-asc, id-desc|

`id`, `id_estado` e `id_cliente` también aceptan la notación `id[]=143&id[]=188`. Una lista vacía no
devuelve presupuestos y un valor no numérico devuelve un error de validación, igual que `conversion` con un
valor desconocido.

### Estado comercial y conversión

Un presupuesto tiene dos datos distintos:

* **Estado comercial** (`id_estado` y `estado`): lo elige el usuario de entre los estados de la cuenta
  (ver [estados de presupuestos](get_presupuestos_estados_lista.md)), por ejemplo Pendiente, Confirmado o
  Cancelado. Se cambia con [editar-estado](put_presupuestos_editar_estado.md). Convertir el presupuesto o anular
  el comprobante generado no lo modifica. `id_estado` `0` indica que el presupuesto no tiene un estado del
  catálogo: en presupuestos antiguos `estado` puede conservar un texto histórico que ya no está en el catálogo
  (por ejemplo, un estado renombrado o eliminado).
* **Conversión** (`conversion`): la calcula Cianbox a partir de los comprobantes generados y no se edita.
  `vendido` si tiene una venta (`id_venta`), `remitido` si tiene un remito (`id_remito_venta`) y no una venta,
  `pedido` si tiene un pedido (`id_pedido`) y ninguno de los anteriores, y `sin_convertir` si no tiene ninguno.

### Otros campos

* `numero`: punto de venta y número del talonario, como se ve en Cianbox (`0001-00000010`).
* `cliente`: razón social (y nombre de fantasía) del cliente. En un presupuesto hecho a un contacto
  (prospecto) `id_cliente` es `0` y `cliente` es el nombre del contacto. `id_contacto` y `contacto` también
  informan el contacto elegido para un presupuesto a un cliente.
* `neto` y `neto_uni` son la base sin IVA ni tributos; `impuestos_internos` son los tributos por producto, ya
  incluidos en `total`: `neto + IVA + impuestos_internos = total`. Los importes están en la moneda del
  presupuesto (`id_moneda`, con su `cotizacion`).
* `alicuota` de cada detalle es el factor de IVA (1.21 para 21 %), como en pedidos.
* `texto_principal` y `texto_secundario` son HTML.
* `referencia_externa`: identificador del presupuesto en el sistema del integrador, tal como se envió en el
  [alta](post_presupuestos_alta.md). Vacío en los presupuestos cargados desde Cianbox.
* `updated` es la fecha de la última modificación del presupuesto. Cambiar solo los ítems sin cambiar la
  cabecera no la modifica.
* Los presupuestos eliminados (`vigente: false`) se devuelven sin detalles.

### Ejemplo:
```bash
curl -X GET 'https://cianbox.org/micuenta/api/v2/presupuestos?conversion=sin_convertir&id_estado=2&access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```
### Respuesta:

```json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "micuenta",
    "module": "pv_presupuestos",
    "method": "GET",
    "available_fields": [
        "id", "updated", "fecha", "numero", "id_punto_venta", "id_vendedor", "vendedor", "id_cliente",
        "cliente", "id_contacto", "contacto", "id_sucursal", "neto", "impuestos_internos", "total",
        "id_moneda", "cotizacion", "id_forma_pago", "id_estado", "estado", "conversion", "id_pedido",
        "id_remito_venta", "id_venta", "plazo_vencimiento", "fecha_vencimiento", "factibilidad",
        "observaciones", "texto_principal", "texto_secundario", "condicion_pago", "plazo_entrega",
        "referencia", "referencia_externa", "orden_compra", "detalles", "vigente"
    ],
    "page": 1,
    "total_pages": 1,
    "body": [
        {
            "id": 12,
            "updated": "2026-12-15 16:01:08",
            "fecha": "2026-12-15",
            "numero": "0001-00000011",
            "id_punto_venta": 72,
            "id_vendedor": 44,
            "vendedor": "Bilbo Bolsón",
            "id_cliente": 75,
            "cliente": "EC Argentina SRL",
            "id_contacto": 0,
            "contacto": "",
            "id_sucursal": 1,
            "neto": 2600,
            "impuestos_internos": 329,
            "total": 3422.5,
            "id_moneda": 1,
            "cotizacion": 1,
            "id_forma_pago": 1,
            "id_estado": 2,
            "estado": "Confirmado",
            "conversion": "sin_convertir",
            "id_pedido": 0,
            "id_remito_venta": 0,
            "id_venta": 0,
            "plazo_vencimiento": 15,
            "fecha_vencimiento": "2026-12-30",
            "factibilidad": 80,
            "observaciones": "Cliente pidió llamar el lunes",
            "texto_principal": "<p>Según lo conversado, le acercamos la cotización.</p>",
            "texto_secundario": "",
            "condicion_pago": "Contado",
            "plazo_entrega": "",
            "referencia": "REF-API-1",
            "referencia_externa": "WEB-1234",
            "orden_compra": "",
            "detalles": [
                {
                    "id": 20,
                    "id_producto": 106936,
                    "detalle": "Producto con impuestos internos",
                    "cantidad": 2,
                    "alicuota": 1.21,
                    "neto_uni": 1000
                },
                {
                    "id": 22,
                    "id_producto": 0,
                    "detalle": "Instalación",
                    "cantidad": 1,
                    "alicuota": 1.105,
                    "neto_uni": 500
                }
            ],
            "vigente": true
        }
    ]
}
```
