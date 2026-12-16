### Descripción:

Obtiene un cliente o lista de clientes

### URL:

`https://cianbox.org/{cuenta}/api/v2/clientes`

o

`https://cianbox.org/{cuenta}/api/v2/clientes/lista`

### Método: GET

### Parámetros:

|Parámetro       |Requerido |Descripción                                   |
|----------------|----------|----------------------------------------------|
|access_token    |SI        |Token de acceso válido                        |
|id              |NO        |id del/los clientes ej. 1566 o 143,188,19     |
|numero_documento|NO        |Número de documento del/los clientes ej. 99888777 o 20334445556,99777888,27990001114. Se aceptan solo valores numéricos, sin puntos, guiones, etc.|
|page            |NO        |Página solicitada                             |
|limit           |NO        |Límite de ítems por petición                  |
|fields          |NO        |Cualquiera de los listados en **available_fields** separados por comas, valor predeterminado: todos los campos. ej. &fields=id,updated,razon|
|order           |NO        |Ordena el listado, acepta los valores: create-date-asc, create-date-desc, modified-date-asc, modified-date-desc, id-asc, id-desc|


### Ejemplo:
```bash
curl -X GET 'https://cianbox.org/micuenta/api/v2/clientes?access_token=CBX_AT-TcIHdWOvdpIMNsXG...'
```
### Respuesta:

```json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "micuenta",
    "module": "pv_clientes",
    "method": "GET",
    "available_fields": [
        "id",
        "updated",
        "razon",
        "condicion",
        "tipo_documento",
        "numero_documento",
        "domicilio",
        "localidad",
        "provincia",
        "telefono",
        "celular",
        "email",
        "ctacte",
        "plazo",
        "limite",
        "saldo",
        "descuento",
        "listas_precio",
        "observaciones",
        "usuarios",
        "id_categoria",
        "etiquetas",
        "contactos",
        "domicilios_entrega"
    ],
    "page": 1,
    "total_pages": 1,
    "body": [
        {
            "id": 17,
            "updated": "2018-09-17 13:05:25",
            "razon": "Juan Ignacio Innomindado",
            "condicion": "RI",
            "tipo_documento": "CUIT",
            "numero_documento": "30999999991",
            "domicilio": "San Martín 1234",
            "localidad": "Santa Rosa de Calamuchita",
            "provincia": "Córdoba",
            "telefono": "3546555555",
            "celular": "3546888888",
            "email": "juanignacio@mail.com.ar",
            "ctacte": true,
            "plazo": 30,
            "limite": 45000,
            "saldo": 23781.32,
            "descuento": 0,
            "listas_precio": [0,2,3,4],
            "observaciones": "Abono hasta octubre 2018 $2805",
            "id_categoria": 2,
            "etiquetas": [
                {"id": 7, "nombre": "Mayorista", "vigente": true},
                {"id": 12, "nombre": "Servicio técnico", "vigente": true}
            ],
            "contactos": [
                {
                    "id": 31,
                    "nombre": "María Gómez",
                    "telefono1": "3546111111",
                    "telefono2": "",
                    "email": "compras@mail.com.ar"
                }
            ],
            "domicilios_entrega": [
                {
                    "id": 54,
                    "domicilio": "Belgrano 450",
                    "id_localidad": 1234,
                    "localidad": "Villa General Belgrano",
                    "provincia": "Córdoba",
                    "id_empresa_transporte": 3,
                    "empresa_transporte": "Expreso Serrano"
                }
            ]
        }
    ]
}
```

### Aclaraciones:

`id_categoria` es la categoría del cliente (una sola, `0` si no tiene). Las
etiquetas son independientes de la categoría.

`etiquetas` es siempre un array de objetos `{id, nombre, vigente}`, ordenado por
nombre, y vacío (`[]`) si el cliente no tiene etiquetas. `vigente` indica si la
etiqueta sigue habilitada en el catálogo de etiquetas de clientes
(`GET /api/v2/clientes/etiquetas`): un cliente puede conservar una etiqueta que
después se deshabilitó.

`contactos` es siempre un array de objetos `{id, nombre, telefono1, telefono2, email}`
con los contactos vigentes del cliente, ordenado por `id`, y vacío (`[]`) si no
tiene contactos.

`domicilios_entrega` es siempre un array con los domicilios de entrega vigentes del
cliente, ordenado por `id`, y vacío (`[]`) si no tiene. No incluye el domicilio
fiscal, que ya viene en `domicilio`, `localidad` y `provincia`. El `id` es el que
recibe `entrega.id_domicilio_entrega` en `POST /api/v2/ventas/alta`.
`id_empresa_transporte` es `0` y `empresa_transporte` vacío si el domicilio no tiene
transporte asignado.

Agregar, modificar o dar de baja un contacto o un domicilio de entrega actualiza el
campo `updated` del cliente, así que el cambio aparece al consultar con
`updated_since`. Para no traer estos arrays, pedir los campos necesarios con
`fields`.