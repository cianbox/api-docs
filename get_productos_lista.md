### Descripción:

Obtiene un producto o lista de productos

### URL:

`https://cianbox.org/{cuenta}/api/v2/productos`

o

`https://cianbox.org/{cuenta}/api/v2/productos/lista`

### Método: GET

### Parámetros:

|Parámetro     |Requerido |Descripción                                   |
|--------------|----------|----------------------------------------------|
|access_token  |SI        |Token de acceso válido                        |
|id            |NO        |id del/los productos ej. 1566 o 1433,1788,19  |
|codigo_interno|NO        |Código interno del/los productos ej. ABC123 o ACC887,VTE645,MTY698|
|codigo_barras |NO        |Código de barras del/los productos ej. 77912879 o 78456327,74578214,73657842|
|id_temporada  |NO        |id de la temporada del/los productos ej. 2 o 1,2,3|
|con_stock     |NO        |Devuelve solo los productos con stock mayor a cero|
|con_disponible|NO        |Devuelve solo los productos con (stock - reservas) mayor a cero|
|page          |NO        |Página solicitada                             |
|limit         |NO        |Límite de ítems por petición                  |
|fields        |NO        |Cualquiera de los listados en **available_fields** separados por comas, valor predeterminado: todos los campos. ej. &fields=id,updated,producto|
|order         |NO        |Ordena el listado, acepta los valores: create-date-asc, create-date-desc, modified-date-asc, modified-date-desc, id-asc, id-desc|
|updated_since |NO        |Devuelve los productos cuyo `updated` es posterior a la fecha indicada, con el formato `AAAA-MM-DD HH:MM:SS` y la hora de Argentina. Ver [Lecturas incrementales](#lecturas-incrementales). ej. &updated_since=2026-12-18 09:00:00|
|incluir_stock |NO        |Con `1` y `updated_since`, suma los productos cuyo stock o reserva en alguna sucursal cambió después de esa fecha. Sin este parámetro, `updated_since` no considera los cambios de stock.|


### Lecturas incrementales

`updated_since` compara contra `updated`, que cambia al editar la ficha del producto o su precio base. No cambia con los movimientos de stock y de reservas, ni con algunos cambios de precio, por ejemplo en una lista de precios puntual o los recalculados por costo o cotización. Para recibir también los cambios de stock y de reservas en la misma consulta, agregá `incluir_stock=1`:

```bash
curl -X GET 'https://cianbox.org/micuenta/api/v2/productos?access_token=CBX_AT-TcIHdWOvdpIMNsXG...&updated_since=2026-12-18%2009:00:00&incluir_stock=1&fields=id,updated,stock_sucursal'
```

- Con `incluir_stock=1`, `updated_since` tiene que tener el formato `AAAA-MM-DD` o `AAAA-MM-DD HH:MM:SS`. Si no, la API responde con error.
- El resultado incluye los combos cuyo stock se recalculó por un cambio de sus componentes.
- Como cursor, usá la hora de Argentina de tu propio reloj al empezar la lectura anterior, menos un margen (por ejemplo, 5 minutos), y procesá los resultados por ID para descartar repetidos. No uses como cursor el mayor `updated` recibido: algunos procesos lo graban con otro reloj y podrías saltearte cambios.
- Un recálculo general del stock de la cuenta hace que todos los productos aparezcan como modificados.
- No informa los productos dados de baja ni las sucursales que dejan de tener stock registrado. Para detectarlos, hacé periódicamente una lectura completa sin `updated_since`.
- Los webhooks `productos` siguen siendo la vía principal para enterarse de un cambio. Esta consulta sirve para recuperar cambios después de un corte.

### Ejemplo:
```bash
curl -X GET 'https://cianbox.org/micuenta/api/v2/productos?access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```
### Respuesta:

```json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "micuenta",
    "module": "pv_productos",
    "method": "GET",
    "available_fields": [
        "id",
        "updated",
        "producto",
        "id_marca",
        "marca",
        "id_categoria",
        "categoria",
        "descripcion",
        "precio_actualizado",
        "codigo_interno",
        "codigo_barras",
        "codigo_ramatel",
        "costo",
        "stock_total",
        "stock_sucursal",
        "reservado",
        "cantidad_minima",
        "cantidad_critica",
        "precio_neto",
        "precio_oferta",
        "oferta",
        "precios",
        "alicuota_iva",
        "tributos",
        "ubicacion",
        "talle",
        "color",
        "genero",
        "temporada",
        "material",
        "estado",
        "garantia",
        "imagenes",
        "detalle_imagenes",
        "vigente",
        "alto",
        "ancho",
        "profundidad",
        "peso",
        "bultos",
        "componentes"
    ],
    "page": 1,
    "total_pages": 1,
    "body": [
        {
            "id": 17533,
            "updated": "2018-08-02 22:06:19",
            "producto": "DVD BULK X50 IMPRIMIBLE TELTRON -R 16X",
            "id_marca": 70,
            "marca": "TELTRON",
            "id_categoria": 15,
            "categoria": "CD/DVD/CASE",
            "descripcion": "Descripción del producto",
            "precio_actualizado": "2018-05-20",
            "codigo_interno": "DVD-00001",
            "codigo_barras": "9876546543553",
            "codigo_ramatel": "H-12345",
            "costo": 8.456,
            "stock_total": 50,
            "stock_sucursal": [
                {
                    "id_sucursal": 1,
                    "stock": 30,
                    "reservado": 0,
                    "disponible": 30
                },
                {
                    "id_sucursal": 2,
                    "stock": 20,
                    "reservado": 5,
                    "disponible": 15
                }
            ],
            "reservado": 0,
            "cantidad_minima": 0,
            "cantidad_critica": 0,
            "precio_neto": 12.3967,
            "precio_oferta": 25000,
            "precio_oferta_calculado": 25000,
            "oferta": true,
            "detalle_oferta": {
                "precio_oferta_neto": 25000,
                "precio_oferta_final": 30250,
                "precio_oferta_neto_calculado": 25041.3223,
                "precio_oferta_final_calculado": 30300,
                "precio_original_neto": 28700,
                "precio_original_final": 34727,
                "precio_original_neto_calculado": 28760.3306,
                "precio_original_final_calculado": 34800
            },
            "precios": [
                {
                    "id_lista_precio": 0,
                    "updated": "2018-08-09 19:14:16",
                    "id_moneda": 2,
                    "neto": 0.4379,
                    "final": 0.5299,
                    "redondeo": 5,
                    "neto_calculado": 12.3967,
                    "final_calculado": 15,
                    "iva": 0.092,
                    "tributos": 0,
                    "iva_calculado": 2.6033,
                    "tributos_calculado": 0
                },
                {
                    "id_lista_precio": 1,
                    "updated": "2018-08-09 19:14:16",
                    "id_moneda": 2,
                    "neto": 0.4681,
                    "final": 0.5664,
                    "redondeo": 5,
                    "neto_calculado": 16.5289,
                    "final_calculado": 20,
                    "iva": 0.0983,
                    "tributos": 0,
                    "iva_calculado": 3.4711,
                    "tributos_calculado": 0
                },
                {
                    "id_lista_precio": 2,
                    "updated": "2018-08-09 19:14:16",
                    "id_moneda": 2,
                    "neto": 0.5013,
                    "final": 0.6066,
                    "redondeo": 5,
                    "neto_calculado": 16.5289,
                    "final_calculado": 20,
                    "iva": 0.1053,
                    "tributos": 0,
                    "iva_calculado": 3.4711,
                    "tributos_calculado": 0
                }
            ],
            "alicuota_iva": 1.21,
            "tributos": [],
            "ubicacion": "",
            "talle": "",
            "color": "",
            "genero": null,
            "temporada": "",
            "material": "",
            "estado": "Nuevo",
            "garantia": "90 días desde la entrega",
            "imagenes": [
                "https://cianbox.org/micuenta/uploads/pv_productos/2018/08/1534977203f036a7ff4bbf5fa28c5a74f382ae61fa.jpg",
                "https://cianbox.org/micuenta/uploads/pv_productos/2018/08/1534977362a807ca81acdd483d2dcd9247a54db4f6.png"
            ],
             "detalle_imagenes": [
                  {
                      "id_imagen": 1794,
                      "orden": 0,
                      "url": "https://cianbox.org/micuenta/uploads/pv_productos/2018/08/1534977203f036a7ff4bbf5fa28c5a74f382ae61fa.jpg"
                  },
                  {
                      "id_imagen": 1874,
                      "orden": 1,
                      "url": "https://cianbox.org/micuenta/uploads/pv_productos/2018/08/1534977362a807ca81acdd483d2dcd9247a54db4f6.png"
                  }
              ],
            "vigente": true,
            "alto": 100,
            "ancho": 120,
            "profundidad": 45,
            "peso": 1.75,
            "bultos": [
                {
                    "numero_bulto": 1,
                    "alto": 20,
                    "ancho": 30,
                    "profundidad": 15,
                    "peso": 2.5,
                    "exclusivo_variante": false
                },
                {
                    "numero_bulto": 2,
                    "alto": 10,
                    "ancho": 10,
                    "profundidad": 10,
                    "peso": 0.8,
                    "exclusivo_variante": false
                }
            ]
        }
    ]
}
```

Cuando el producto es un combo, la respuesta incluye el campo `componentes` con
su composición vigente. Los productos que no son combos mantienen la estructura
actual y no incluyen este campo.

Cada componente informa el identificador y los códigos del producto, la cantidad
necesaria para formar una unidad del combo y su nombre.

```json
{
    "id": 17534,
    "producto": "Combo de ejemplo",
    "componentes": [
        {
            "id": 17533,
            "codigo_interno": "DVD-00001",
            "codigo_barras": "9876546543553",
            "cantidad_relacionada": 2,
            "producto": "DVD BULK X50 IMPRIMIBLE TELTRON -R 16X"
        }
    ]
}
```

### Tributos por producto (impuestos internos):

- `tributos`: tributos que forman el precio final del producto, por ejemplo
  `[{"id": 1, "nombre": "Impuestos internos", "alicuota": 35}]` (alícuota en
  porcentaje sobre el neto). Es una lista vacía si el producto no tiene tributos.
- En cada elemento de `precios`: `neto + iva + tributos = final` y
  `neto_calculado + iva_calculado + tributos_calculado = final_calculado`.
  Sin tributos, `tributos` y `tributos_calculado` valen 0 y se mantiene
  `neto × alicuota_iva = final`.
- `neto` y `neto_calculado` son la base sin IVA ni tributos: es el valor a enviar
  como `neto_uni` en [Crear un pedido](post_pedidos_alta.md) y
  [Crear una venta](post_ventas_alta.md).

### Bultos:

`bultos` informa los bultos de empaque vigentes del producto, ordenados por
`numero_bulto`, con sus medidas (`alto`, `ancho`, `profundidad`) y su `peso`.
`exclusivo_variante` vale `true` cuando el bulto es exclusivo de esa variante y no
se actualiza al editar los bultos del producto padre. Es una lista vacía si el
producto no tiene bultos cargados. Los campos `alto`, `ancho`,
`profundidad` y `peso` del nivel principal se siguen informando.

### Código RAMATEL:

`codigo_ramatel` es un texto opcional del producto (hasta 64 caracteres). Se
devuelve como cadena, vacía cuando no se informó. Puede solicitarse con
`fields=id,codigo_ramatel`. No se valida contra padrones externos ni se envía a
plataformas de venta.
