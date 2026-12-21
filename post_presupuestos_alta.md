### Descripción:

Crea un nuevo presupuesto, a un cliente o a un contacto (prospecto). El presupuesto se numera con el talonario
y se calculan sus totales, IVA y tributos igual que al cargarlo desde Cianbox.

### URL:

`https://cianbox.org/{cuenta}/api/v2/presupuestos/alta`

Con el método GET devuelve un ejemplo del cuerpo (`request_example`).

### Método: POST

### Parámetros:
```json
{
    "fecha": "2026-12-15",
    "referencia_externa": "WEB-1234",
    "id_cliente": 45,
    "id_contacto": 0,
    "id_sucursal": 1,
    "id_punto_venta": 3,
    "id_vendedor": 12,
    "id_estado": 1,
    "id_moneda": 1,
    "cotizacion": 1,
    "id_forma_pago": 1,
    "plazo_vencimiento": 15,
    "factibilidad": 50,
    "observaciones": "Observaciones internas del presupuesto",
    "texto_principal": "<p>Según lo conversado, le acercamos la cotización.</p>",
    "texto_secundario": "<p>Precios sujetos a disponibilidad de stock.</p>",
    "condicion_pago": "50% anticipo, saldo contra entrega",
    "plazo_entrega": "10 días hábiles",
    "referencia": "Cotización web #1234",
    "orden_compra": "",
    "productos": [
        {
            "id": 67,
            "id_lista_precio": 0,
            "cantidad": 1.0000,
            "alicuota": 21.0000,
            "neto_uni": 974.2500
        },
        {
            "id": 256,
            "id_lista_precio": 2,
            "cantidad": 2.0000,
            "alicuota": 21.0000,
            "neto_uni": 419.0000,
            "descuento": -10
        },
        {
            "id": 0,
            "detalle": "Instalación",
            "cantidad": 1.0000,
            "alicuota": 21.0000,
            "neto_uni": 246.0000
        }
    ]
}
```

|Campo            |Requerido |Descripción |
|-----------------|----------|------------|
|id_cliente       |SI (*)    |Cliente vigente. Junto con `id_contacto`, el contacto tiene que ser de ese cliente|
|id_contacto      |SI (*)    |Contacto vigente. Sin `id_cliente`, el presupuesto se hace al contacto (prospecto)|
|referencia_externa|NO       |Identificador del presupuesto en tu sistema, hasta 256 caracteres, sin saltos de línea ni `<` `>`. Si ya existe un presupuesto vigente con esa referencia, se devuelve ese y no se carga otro (ver Reintentos)|
|fecha            |NO        |AAAA-MM-DD. Por defecto, hoy|
|id_sucursal      |NO        |Por defecto, la sucursal del usuario del token|
|id_punto_venta   |NO        |Talonario de presupuestos de la sucursal (o de todas). Por defecto, el primero habilitado|
|id_vendedor      |NO        |Usuario vendedor. Por defecto, el vendedor del cliente si la cuenta tiene activa la opción de usar el vendedor del cliente en la API; si no, el usuario del token|
|id_estado        |NO        |Estado comercial vigente. Por defecto, "Pendiente" (el mismo que usa Cianbox)|
|id_moneda        |NO        |Moneda vigente. Por defecto, la moneda principal|
|cotizacion       |NO        |Por defecto 1 en la moneda principal y la cotización cargada en otra moneda|
|id_forma_pago    |NO        |Forma de pago vigente. Por defecto, la de la configuración de la cuenta|
|plazo_vencimiento|NO        |Días de validez; calcula `fecha_vencimiento`. Por defecto, la validez configurada|
|factibilidad     |NO        |Entero de 0 a 100. Por defecto 0|
|observaciones, texto_principal, texto_secundario, condicion_pago, plazo_entrega, referencia, orden_compra|NO|Textos. `texto_principal` y `texto_secundario` admiten HTML|
|productos        |SI        |Al menos un producto o concepto|

(*) Uno de los dos es obligatorio.

Cada elemento de `productos`:

|Campo           |Requerido |Descripción |
|----------------|----------|------------|
|id              |SI        |Producto vigente (no un producto padre de variantes). `0` para un concepto sin producto|
|detalle         |NO        |Descripción del renglón. Obligatoria con `id` 0; para productos, por defecto la descripción del producto|
|id_lista_precio |NO        |Lista de precio del producto (define si tiene precio único). Por defecto 0|
|cantidad        |SI        |Distinta de cero|
|alicuota        |SI        |IVA en porcentaje: 0 (exento), 2.5, 5, 10.5, 21 o 27|
|neto_uni        |SI        |Precio unitario neto, ya con descuentos y recargos|
|descuento       |NO        |Porcentaje informativo que se muestra en el renglón (negativo para un descuento). No modifica `neto_uni`|

`neto_uni` es el precio unitario neto, sin IVA ni tributos por producto (impuestos internos): el `neto` o
`neto_calculado` que informa `productos/lista` para la lista de precio. Si el producto tiene tributos el
presupuesto los calcula con la configuración del contribuyente del talonario y los suma al total; con precio
único el presupuesto respeta el precio final de la lista (neto + IVA + tributos). Los renglones se guardan en el
orden recibido, sin unificar productos repetidos.

### Ejemplo:
```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"id_cliente":1300,"referencia_externa":"WEB-1234","plazo_vencimiento":15,"referencia":"Cotización web #1234","productos":[ \
{"id":1791,"cantidad":1,"alicuota":21,"neto_uni":350}, \
{"id":0,"detalle":"Instalación","cantidad":1,"alicuota":21,"neto_uni":120}]}' \
'https://cianbox.org/micuenta/api/v2/presupuestos/alta?access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```
### Respuesta:
```json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "micuenta",
    "module": "pv_presupuestos",
    "method": "POST",
    "body": {
        "status": "ok",
        "description": "El presupuesto se cargó correctamente",
        "id": 321,
        "numero": "0001-00000304",
        "id_estado": 1,
        "estado": "Pendiente",
        "referencia_externa": "WEB-1234",
        "existente": false
    }
}
```
|Valor         |Descripción |
|--------------|------------|
|status        |Estado de la petición: **ok** o **error**|
|description   |Descripción de la petición o del error de validación|
|id            |ID del presupuesto|
|numero        |Punto de venta y número del presupuesto|
|id_estado     |Estado comercial con el que quedó|
|estado        |Nombre del estado comercial|
|referencia_externa|La referencia externa del presupuesto (vacía si no se envió)|
|existente     |`true` si ya había un presupuesto vigente con esa `referencia_externa` y se devolvió ese sin cargar otro; `false` si se cargó uno nuevo|
|warning       |Solo si el presupuesto se cargó pero no se pudo aplicar el `id_estado` pedido o guardar la `referencia_externa`. El presupuesto existe: no repitas el alta. El estado se cambia con [editar-estado](put_presupuestos_editar_estado.md)|

### Reintentos

Enviá una `referencia_externa` única por presupuesto (por ejemplo, el id del pedido en tu sistema). Si la
petición se corta o la respuesta es un error que dice que no se recibió la respuesta del proceso, el presupuesto
pudo haberse cargado igual: reintentá con la misma `referencia_externa`. Si el presupuesto ya existe y está
vigente, la respuesta es `ok` con ese presupuesto y `existente: true`, sin cargar otro. También podés buscarlo
con [presupuestos/lista](get_presupuestos_lista.md) y el filtro `referencia_externa`.

Las altas simultáneas con la misma `referencia_externa` se atienden de a una. Si la anterior tarda más de 20
segundos, la respuesta es un error que pide consultar la lista antes de reintentar. Un presupuesto eliminado no
cuenta: con su referencia se carga uno nuevo. Sin `referencia_externa` no hay control de duplicados.
