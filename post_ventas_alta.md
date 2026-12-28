### Descripción:

Crea una nueva venta reutilizando el circuito real del sistema. Soporta venta directa, facturación de pedido y facturación de venta de Mercado Libre.

### URL:

`https://cianbox.org/{cuenta}/api/v2/ventas/alta`

### Método: POST

### Payload base:
```json
{
    "fecha": "2026-04-01",
    "origen": {
        "tipo": "directa"
    },
    "id_cliente": 256,
    "id_canal_venta": 1,
    "forma_pago": "cuenta_corriente",
    "id_punto_venta": 1,
    "id_moneda": 1,
    "cotizacion": 1,
    "observaciones": "Venta generada por integracion API",
    "fecha_vencimiento": "2026-04-30",
    "entrega": {
        "id_pv_remito": 0,
        "id_domicilio_entrega": 0,
        "id_empresa_transporte": 0,
        "cantidad_bultos": 0,
        "observaciones_remito": ""
    },
    "productos": [
        {
            "id": 95,
            "cantidad": 1,
            "neto_uni": 16211,
            "alicuota": 21
        }
    ],
    "percepciones": []
}
```

### Formas de pago soportadas:

|Valor|Descripción|
|---|---|
|`cuenta_corriente`|Genera la venta en cuenta corriente|
|`contado_mixto`|Genera la venta y luego un recibo/cobro imputando la misma venta|
|`efectivo`|Genera la venta cobrada en efectivo|
|`tarjeta_credito`|Requiere bloque `tarjeta`|
|`tarjeta_debito`|Requiere bloque `tarjeta`|
|`financiacion_propia`|Requiere bloque `financiacion`|

### Orígenes soportados:

|Campo|Uso|
|---|---|
|`tipo = "directa"`|Venta normal con `productos[]` obligatorios|
|`tipo = "pedido"`|Debe informar `id_pedido`; los ítems se reconstruyen desde el pedido|
|`tipo = "mercadolibre"`|Debe informar `id_venta_ml`; los ítems se reconstruyen desde la venta de ML. `id_cliente` puede omitirse si la venta de ML tiene datos suficientes para detectar o crear el cliente. `forma_pago` y, si corresponde, `tarjeta.*` deben venir siempre por payload. `entrega.id_pv_remito` no toma defaults desde la configuración de ML|

### Bloques condicionales:

#### `tarjeta`

Se usa con `forma_pago = "tarjeta_credito"` o `forma_pago = "tarjeta_debito"`.

```json
{
    "tarjeta": {
        "id_tarjeta": 32,
        "id_entidad": 1,
        "cuotas": 2,
        "cupon": "998877",
        "numero_lote": "77"
    }
}
```

#### `financiacion`

Se usa con `forma_pago = "financiacion_propia"`.

```json
{
    "financiacion": {
        "entrega": 1000,
        "periodicidad": "mensual",
        "cuotas": 3,
        "primer_vencimiento": "2026-05-10",
        "dia_vencimiento": 10,
        "dia_semana": "monday",
        "dia_anio": "10/05",
        "codigo_autorizacion": "AUT-123"
    }
}
```

#### `cobro`

Se usa con `forma_pago = "contado_mixto"`.

```json
{
    "cobro": {
        "id_punto_venta": 7,
        "fecha": "2026-04-01",
        "observaciones": "Cobro contado mixto",
        "efectivo": 10000,
        "tarjetas": [
            {
                "tipo": "credito",
                "id_tarjeta": 32,
                "id_entidad": 1,
                "cuotas": 2,
                "cupon": "551122",
                "numero_lote": "88",
                "monto": 9615.31
            }
        ],
        "depositos": [],
        "retenciones": [],
        "valores": []
    }
}
```

#### `id_sucursal`, `id_caja` e `id_sucursal_stock`

Opcionales. Son enteros y van en el primer nivel del payload.

|Campo|Uso|Si se omite|
|---|---|---|
|`id_sucursal`|Sucursal en la que se registra la venta o la nota|Se usa la sucursal del usuario de la API|
|`id_caja`|Caja en la que se registra la operación|Se usa la caja del usuario de la API|
|`id_sucursal_stock`|Sucursal en la que se mueve el stock, si es distinta de la de la venta|Se usa la sucursal de la venta. En ventas de Mercado Libre, la sucursal de la reserva, si tiene una|

- Si el talonario (`id_punto_venta`) está asignado a una sucursal, tiene que ser la misma de la venta.
- La caja tiene que pertenecer a la sucursal de la venta. Si enviás un `id_sucursal` distinto del que tiene el usuario
  de la API, enviá también el `id_caja` correspondiente.
- `id_sucursal_stock` sólo cambia dónde se mueve el stock. No modifica la sucursal, el talonario ni la caja.
- Con `origen.tipo = "pedido"`, la sucursal del pedido no se toma automáticamente. Si es otra, enviá `id_sucursal`.

##### Stock en las notas de crédito

- Con `tipo_nc = 1` (devolución) y `entrega.id_pv_remito = 0`, el stock reingresa en `id_sucursal_stock` o, si se omite,
  en la sucursal de la nota. **No se toma automáticamente la sucursal de la factura asociada**: si la venta salió de otra
  sucursal, informala en `id_sucursal_stock`.
- Con `entrega.id_pv_remito = "no_stock"`, la nota no mueve stock.
- Con `tipo_nc = 2` (descuento) o `3` (merma), el stock no cambia.

```json
{
    "tipo_nc": 1,
    "comprobantes_asociados": [990305],
    "id_sucursal_stock": 2,
    "entrega": { "id_pv_remito": 0 }
}
```

#### `comprobantes_asociados`

Opcional. Se usa al emitir una nota de crédito o una nota de débito para informar los comprobantes que ajusta.

```json
{
    "comprobantes_asociados": [990305]
}
```

- Es un array de hasta 50 IDs de venta (`id` de `ventas/lista`), enteros positivos y sin repetir.
- Si se omite, o se envía `null` o `[]`, el alta funciona igual que antes.
- Sólo se admite si `id_punto_venta` es un talonario de nota de crédito o de nota de débito. Para elegir el
  talonario podés usar `GET /api/v2/ventas/puntos_venta` con `nota_credito=1` o `nota_debito=1` e `id_venta_a`.
  Con `nota_debito=1` ese listado también devuelve talonarios de factura, que no aceptan `comprobantes_asociados`.
  Elegí un talonario cuya letra coincida con la del comprobante de origen: el listado no filtra por letra.
- Si el talonario es de nota de crédito o de débito electrónica, `comprobantes_asociados` es obligatorio. Las notas
  no electrónicas (por ejemplo, NC X) pueden emitirse sin comprobantes asociados.
- Cada comprobante asociado debe:
  - existir, estar vigente y no estar anulado;
  - ser del mismo cliente que la nota (`id_cliente`);
  - tener la misma letra, la misma fiscalidad y el mismo contribuyente que el talonario de la nota;
  - si el talonario es electrónico, ser electrónico y tener CAE;
  - para una nota de crédito, no ser otra nota de crédito; para una nota de débito, no ser un tique.
- En una nota de crédito, el total no puede superar el saldo no acreditado de los comprobantes asociados: la suma
  de sus totales menos las notas de crédito vigentes que ya los tienen asociados. Si alguno está en otra moneda,
  se convierte con la cotización actual de su moneda, el mismo criterio que usa la imputación en cuenta corriente.
- `productos[].id_detalle_venta_origen` sólo se admite con un único comprobante asociado y debe pertenecer a ese
  comprobante.
- Para acreditar una factura completa, tomá los renglones y las `percepciones` de `GET /api/v2/ventas`. Ver
  [Datos para emitir una nota de crédito](get_ventas_lista.md#datos-para-emitir-una-nota-de-crédito).
- Limitaciones:
  - `productos[].id_detalle_venta_origen` no se admite con varios comprobantes asociados. En ese caso, emití una
    nota por comprobante.
  - Si una nota de crédito previa asocia varias facturas, se descuenta completa del saldo de cada pedido que incluya
    alguna de ellas, aunque no se envíen todas. Por eso el control puede rechazar una nota que el saldo real admitiría.

|Código de error|Motivo|
|---|---|
|`invalid_associated_documents`|El campo no es un array, tiene más de 50 IDs, un ID que no es un entero positivo o IDs repetidos.|
|`associated_documents_required`|El talonario es de nota de crédito o de débito electrónica y no se envió `comprobantes_asociados`.|
|`associated_documents_not_allowed`|`id_punto_venta` no es un talonario de nota de crédito ni de nota de débito.|
|`associated_document_not_found`|El comprobante asociado no existe.|
|`associated_document_not_active`|El comprobante asociado no está vigente o está anulado.|
|`associated_document_client_mismatch`|El comprobante asociado es de otro cliente.|
|`associated_document_invalid_type`|El comprobante no admite ese tipo de nota (NC sobre NC o ND sobre tique).|
|`associated_document_taxpayer_mismatch`|El comprobante asociado es de otro contribuyente que el talonario.|
|`associated_document_letter_mismatch`|El comprobante asociado tiene otra letra que el talonario.|
|`associated_document_fiscal_mismatch`|El comprobante asociado tiene otra fiscalidad que el talonario.|
|`associated_document_not_electronic`|El talonario es electrónico y el comprobante asociado no.|
|`associated_document_without_cae`|El talonario es electrónico y el comprobante asociado todavía no tiene CAE.|
|`associated_documents_balance_exceeded`|El total de la nota de crédito supera el saldo no acreditado de los comprobantes asociados.|
|`multiple_associated_documents_with_origin_detail`|Se informó `productos[].id_detalle_venta_origen` con más de un comprobante asociado.|
|`associated_document_detail_mismatch`|Algún `productos[].id_detalle_venta_origen` no pertenece al comprobante asociado.|

### Reglas importantes:

- `id_punto_venta` es obligatorio y siempre se numera automáticamente.
- Para emitir una nota de crédito, `tipo_nc` es obligatorio: `1` (devolución), `2` (descuento) o `3` (merma).
  Puede enviarse como número entero o string; también se aceptan `"devolucion"`, `"descuento"` y `"merma"`. Las
  ventas normales no requieren este campo.
- Para emitir una nota de crédito o de débito electrónica, `comprobantes_asociados` es obligatorio. Ver el bloque
  `comprobantes_asociados`.
- `neto_uni` es el precio unitario sin IVA ni tributos por producto (el `neto` de `productos/lista`), con o sin
  precio único. Con precio único el sistema arma el precio final (neto + IVA + tributos) y lo respeta también en
  talonarios no fiscales; sin precio único, en talonarios no fiscales el renglón no lleva IVA ni tributos.
- Los tributos por producto (impuestos internos) se calculan automáticamente en talonarios fiscales y se suman al
  total. En talonarios no fiscales no se discriminan.
  Si se calculan, una percepción manual de impuestos internos (`id_impuesto = 10`) en `percepciones[]` se ignora
  para no duplicarlos.
- La factura electrónica se genera siempre en forma diferida. Al registrar una factura electrónica, la API la encola
  automáticamente para pedir el CAE. La respuesta exitosa confirma el registro y el encolado, o la existencia de un
  pedido de CAE o de un CAE previo.
- Las percepciones automáticas no se resuelven dentro del alta. Deben obtenerse antes con `POST /api/v2/ventas/percepciones/preview`.
- `percepciones[]` es opcional y puede incluir percepciones manuales o las obtenidas desde el preview.
- `entrega.id_pv_remito = 0` (o el campo omitido) significa remito interno. Si la venta tiene ítems que mueven stock, el sistema genera igualmente el remito con `id_punto_venta = 0`.
- `entrega.id_pv_remito > 0` usa un talonario real de remito.
- `entrega.id_pv_remito = "pendiente"` no genera remito y no mueve stock.
- `entrega.id_pv_remito = "no_stock"` no genera remito y no mueve stock.
- La sucursal de la venta y la del stock se definen con `id_sucursal` e `id_sucursal_stock`. Ver el bloque
  `id_sucursal`, `id_caja` e `id_sucursal_stock`, que también explica en qué sucursal reingresa el stock de una nota de
  crédito.
- En `contado_mixto`, `cobro.id_punto_venta` debe ser un talonario de cobros/recibos y debe coincidir en fiscalidad con la venta.
- La suma de `efectivo + tarjetas + depositos + retenciones + valores` debe ser igual al total final de la venta.
- `cobro.depositos[]` usa el shape (`id_cuenta`, `fecha`, `numero`, `monto`) y cubre tanto depósitos como transferencias bancarias.
- `cobro.transferencias[]` ya no forma parte del contrato público y devuelve error. Todos los movimientos bancarios deben informarse en `cobro.depositos[]`.
- `cobro.retenciones[]` requiere `id_retencion` o `id_tipo_retencion`, `punto_venta`, `numero`, `monto_sujeto` y `monto_retenido`. Los demás campos son opcionales.
- `cobro.valores[]` requiere `id_entidad`, `numero_cheque`, `fecha_cheque`, `fecha_vencimiento` y `monto`. Los demás campos del cheque/valor son opcionales.
- `forma_pago = "tarjeta_credito"` y `forma_pago = "tarjeta_debito"` persisten el dato de la tarjeta en la venta, no generan recibo.
- `forma_pago = "financiacion_propia"` genera la estructura de cuotas en cuenta corriente según el bloque `financiacion`.

### Errores fiscales del alta:

- Si `body.code` es `sale_fiscal_tax_config_unavailable`, el alta se interrumpió antes de guardar la venta. Podés reenviarla cuando se restablezca la consulta de tributos.
- Si `body.code` es `sale_fiscal_data_incomplete`, la venta quedó registrada con datos fiscales incompletos. Usá `body.id_venta` para revisarla: no se podrá pedir su CAE hasta que se regularicen sus datos fiscales.
- Si `body.code` es `sale_fiscal_queue_unconfirmed`, la venta quedó registrada pero no se pudo confirmar su encolado para pedir el CAE. Usá `body.id_venta` para verificar o pedir el CAE desde Ventas. Si el cobro de contado mixto ya se registró, `body.id_recibo` identifica ese recibo.

Si la respuesta incluye `body.id_venta`, reenviar el alta puede crear otra venta.

### Casos de uso

#### 1. Venta directa en cuenta corriente
```json
{
    "fecha": "2026-04-01",
    "origen": { "tipo": "directa" },
    "id_cliente": 256,
    "id_canal_venta": 1,
    "forma_pago": "cuenta_corriente",
    "id_punto_venta": 1,
    "id_moneda": 1,
    "cotizacion": 1,
    "productos": [
        { "id": 95, "cantidad": 1, "neto_uni": 16211, "alicuota": 21 }
    ],
    "percepciones": []
}
```

#### 2. Venta directa con percepciones manuales
```json
{
    "fecha": "2026-04-01",
    "origen": { "tipo": "directa" },
    "id_cliente": 257,
    "id_canal_venta": 1,
    "forma_pago": "cuenta_corriente",
    "id_punto_venta": 1,
    "id_moneda": 1,
    "cotizacion": 1,
    "productos": [
        { "id": 95, "cantidad": 1, "neto_uni": 16211, "alicuota": 21 }
    ],
    "percepciones": [
        {
            "id_tipo_percepcion": 1,
            "id_regimen": 0,
            "id_impuesto": 4,
            "base_imponible": 16211,
            "monto": 100,
            "alicuota": 0.6169
        }
    ]
}
```

#### 3. Facturación de pedido
```json
{
    "fecha": "2026-04-01",
    "origen": {
        "tipo": "pedido",
        "id_pedido": 77416
    },
    "id_cliente": 256,
    "id_canal_venta": 1,
    "forma_pago": "cuenta_corriente",
    "id_punto_venta": 1,
    "id_moneda": 1,
    "cotizacion": 1,
    "percepciones": []
}
```

#### 4. Facturación de venta de Mercado Libre
```json
{
    "fecha": "2026-04-01",
    "origen": {
        "tipo": "mercadolibre",
        "id_venta_ml": 427496
    },
    "forma_pago": "tarjeta_credito",
    "id_punto_venta": 67,
    "entrega": {
        "id_pv_remito": 0
    },
    "tarjeta": {
        "id_tarjeta": 32,
        "id_entidad": 1,
        "cuotas": 1,
        "cupon": "ML-427496",
        "numero_lote": "1"
    },
    "percepciones": []
}
```

#### 5. Venta con tarjeta de crédito
```json
{
    "fecha": "2026-04-01",
    "origen": { "tipo": "directa" },
    "id_cliente": 256,
    "id_canal_venta": 1,
    "forma_pago": "tarjeta_credito",
    "id_punto_venta": 4,
    "id_moneda": 1,
    "cotizacion": 1,
    "productos": [
        { "id": 95, "cantidad": 1, "neto_uni": 16211, "alicuota": 21 }
    ],
    "tarjeta": {
        "id_tarjeta": 32,
        "id_entidad": 1,
        "cuotas": 2,
        "cupon": "998877",
        "numero_lote": "77"
    }
}
```

#### 6. Venta con tarjeta de débito
```json
{
    "fecha": "2026-04-01",
    "origen": { "tipo": "directa" },
    "id_cliente": 256,
    "id_canal_venta": 1,
    "forma_pago": "tarjeta_debito",
    "id_punto_venta": 4,
    "id_moneda": 1,
    "cotizacion": 1,
    "productos": [
        { "id": 95, "cantidad": 1, "neto_uni": 16211, "alicuota": 21 }
    ],
    "tarjeta": {
        "id_tarjeta": 32,
        "id_entidad": 1,
        "cuotas": 1,
        "cupon": "998878",
        "numero_lote": "78"
    }
}
```

#### 7. Venta con financiación propia
```json
{
    "fecha": "2026-04-01",
    "origen": { "tipo": "directa" },
    "id_cliente": 256,
    "id_canal_venta": 1,
    "forma_pago": "financiacion_propia",
    "id_punto_venta": 4,
    "id_moneda": 1,
    "cotizacion": 1,
    "productos": [
        { "id": 95, "cantidad": 1, "neto_uni": 16211, "alicuota": 21 }
    ],
    "financiacion": {
        "entrega": 1000,
        "periodicidad": "mensual",
        "cuotas": 3,
        "primer_vencimiento": "2026-05-10",
        "dia_vencimiento": 10,
        "dia_semana": "monday",
        "dia_anio": "10/05",
        "codigo_autorizacion": "AUT-123"
    }
}
```

#### 8. Venta con contado mixto simple
```json
{
    "fecha": "2026-04-01",
    "origen": { "tipo": "directa" },
    "id_cliente": 257,
    "id_canal_venta": 1,
    "forma_pago": "contado_mixto",
    "id_punto_venta": 1,
    "id_moneda": 1,
    "cotizacion": 1,
    "productos": [
        { "id": 95, "cantidad": 1, "neto_uni": 16211, "alicuota": 21 }
    ],
    "percepciones": [],
    "cobro": {
        "id_punto_venta": 7,
        "fecha": "2026-04-01",
        "efectivo": 10000,
        "tarjetas": [
            {
                "tipo": "credito",
                "id_tarjeta": 32,
                "id_entidad": 1,
                "cuotas": 2,
                "cupon": "551122",
                "numero_lote": "88",
                "monto": 9615.31
            }
        ],
        "depositos": [],
        "retenciones": [],
        "valores": []
    }
}
```

#### 9. Venta con contado mixto completo
```json
{
    "fecha": "2026-04-01",
    "origen": { "tipo": "directa" },
    "id_cliente": 257,
    "id_canal_venta": 1,
    "forma_pago": "contado_mixto",
    "id_punto_venta": 1,
    "id_moneda": 1,
    "cotizacion": 1,
    "productos": [
        { "id": 95, "cantidad": 1, "neto_uni": 16211, "alicuota": 21 }
    ],
    "percepciones": [],
    "cobro": {
        "id_punto_venta": 7,
        "fecha": "2026-04-01",
        "efectivo": 3000,
        "tarjetas": [
            {
                "tipo": "credito",
                "id_tarjeta": 32,
                "id_entidad": 1,
                "cuotas": 2,
                "cupon": "771199",
                "numero_lote": "991",
                "monto": 5000
            }
        ],
        "depositos": [
            {
                "id_cuenta": 1,
                "fecha": "2026-04-01",
                "numero": "22334",
                "monto": 2000
            },
            {
                "id_cuenta": 1,
                "fecha": "2026-04-01",
                "numero": "33445",
                "monto": 4000
            }
        ],
        "retenciones": [
            {
                "id_retencion": 1,
                "fecha": "2026-04-01",
                "fecha_afec": "2026-04-01",
                "punto_venta": 1,
                "numero": 12345678,
                "monto_sujeto": 19615.31,
                "monto_retenido": 3115.31
            }
        ],
        "valores": [
            {
                "id_entidad": 1,
                "sucursal": 0,
                "codigo_postal": 0,
                "emitio": "API TEST",
                "cuit_emitio": "20123456789",
                "numero_cheque": "44556677",
                "numero_cuenta": 123456,
                "fecha_cheque": "2026-04-01",
                "fecha_vencimiento": "2026-04-15",
                "no_a_la_orden": false,
                "echeque": false,
                "cruzado": false,
                "monto": 2500
            }
        ]
    }
}
```

#### 10. Nota de crédito electrónica con comprobante asociado
```json
{
    "fecha": "2026-12-18",
    "origen": { "tipo": "directa" },
    "id_cliente": 256,
    "forma_pago": "cuenta_corriente",
    "id_punto_venta": 12,
    "tipo_nc": 1,
    "comprobantes_asociados": [990305],
    "productos": [
        { "id": 95, "cantidad": 1, "neto_uni": 16211, "alicuota": 21 }
    ],
    "percepciones": []
}
```

### Ejemplo genérico con `curl`
```bash
curl -X POST -H "Content-Type: application/json" \
-d '<payload del caso de uso elegido>' \
'https://cianbox.org/micuenta/api/v2/ventas/alta?access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```

### Respuesta:
```json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "micuenta",
    "module": "pv_ventas",
    "method": "POST",
    "body": {
        "status": "ok",
        "description": "La venta se cargo correctamente",
        "id": 565738,
        "id_recibo": 600922
    }
}
```

|Valor|Descripción|
|---|---|
|`status`|Estado de la petición: **ok** o **error**|
|`description`|Descripción del resultado|
|`id`|ID de la venta|
|`id_recibo`|ID del recibo/cobro generado cuando `forma_pago = contado_mixto`|

### Webhooks

- El alta de venta dispara el evento `ventas`.
- Las modificaciones principales de ventas y remitos vinculados también disparan el evento `ventas`.
- La eliminación lógica y la anulación exitosa de una venta disparan el mismo evento `ventas`, con el ID de la venta afectada.
- El alta del webhook se realiza desde el módulo de notificaciones de API usando `evento = ["ventas"]`.
- También se reciben estos avisos con una suscripción `evento = "all"`.
- El receptor debe consultar la venta por API para conocer el estado posterior (`vigente = 0` para eliminación lógica o `anulado = 1` para anulación) y procesar el aviso de forma idempotente. La operación que origina el aviso no cambia el nombre del evento ni el formato del payload.

El payload conserva el formato vigente:

```json
{
    "event": "ventas",
    "created": "2026-09-29 12:00:00",
    "id": ["123"],
    "endpoint": "ventas"
}
```
