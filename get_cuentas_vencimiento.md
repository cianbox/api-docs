### Descripción

Consulta la fecha de vencimiento de la licencia de una cuenta administrada por un reseller. Devuelve también la fecha registrada en el catálogo de cuentas y la versión necesaria para [actualizar el vencimiento](put_cuentas_vencimiento.md).

### URL

`https://cianbox.org/{reseller}/api/v2/cuentas/vencimiento`

`{reseller}` es la cuenta de Cianbox del reseller al que pertenece la integración. La cuenta que se desea consultar se indica en el parámetro `cuenta`.

### Método: GET

### Requisitos de acceso

- Utilizar un `access_token` válido de la cuenta del reseller, obtenido mediante [Obtener credenciales](post_auth_credentials.md) o [Renovar credenciales](post_auth_refresh.md). Se aplican los requisitos habituales de acceso de API v2.
- La aplicación y el usuario deben estar vigentes y habilitados para acceder.
- Un usuario **rooter** debe habilitar el permiso **Actualización de vencimientos de cuentas** en **Configuración → Integraciones → detalle de la integración API**. En **Scopes efectivos** se identifica como **Administrar vencimientos de cuentas** (`cuentas.vencimiento.gestionar`). El bloque para administrar este permiso sólo está disponible en cuentas reseller.
- El permiso corresponde a la aplicación y permite tanto consultar como actualizar vencimientos. No requiere API Premium; crear una aplicación, obtener un token o activar Premium no lo concede automáticamente. No está disponible para integraciones B2B ni de sólo lectura.
- La cuenta destinataria debe pertenecer al reseller y estar disponible para esta operación. Las cuentas eliminadas, dadas de baja o con otras restricciones administrativas son rechazadas. Tener la licencia vencida no impide por sí solo actualizarla.

Las solicitudes deben usar **HTTPS**. El token permite operar con los permisos de la aplicación: debe mantenerse protegido.

### Parámetros vía URL

| Parámetro | Requerido | Descripción |
| --- | --- | --- |
| `access_token` | Sí | Token de acceso válido de la integración del reseller. |
| `cuenta` | Sí | Identificador de la cuenta destinataria, de 1 a 80 caracteres: letras, números, guion o guion bajo. No es el nombre del cliente ni su ID. |

### Ejemplo

```bash
curl --request GET \
  'https://cianbox.org/reseller_ejemplo/api/v2/cuentas/vencimiento?cuenta=cuenta_ejemplo&access_token=TOKEN_DE_ACCESO'
```

Los nombres de cuenta y el token de los ejemplos deben reemplazarse por los valores de la integración.

### Respuesta

```json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "reseller_ejemplo",
    "module": "cbx_cuentas",
    "method": "GET",
    "timestamp": "2026-11-30 10:00:00",
    "body": {
        "status": "ok",
        "cuenta": "cuenta_ejemplo",
        "fecha_vencimiento_licencia": "2026-11-05",
        "fecha_vencimiento_catalogo": "2026-11-05",
        "version": "d18f21f55462a14aabd4e345700cf38dd29f6b22540bb1b553e0608fb4db990b"
    }
}
```

| Campo de `body` | Descripción |
| --- | --- |
| `status` | `ok` cuando la consulta se completa. |
| `cuenta` | Identificador de la cuenta consultada. |
| `fecha_vencimiento_licencia` | Vencimiento efectivo de la licencia, en formato `YYYY-MM-DD`, o `null` si no está configurado. |
| `fecha_vencimiento_catalogo` | Vencimiento registrado en el catálogo de cuentas, en formato `YYYY-MM-DD`, o `null` si no está configurado. Puede diferir del efectivo; la consulta no modifica ninguna fecha. |
| `version` | Valor opaco que representa el estado consultado. Se debe copiar sin modificar en una nueva actualización; no debe calcularse en la aplicación. |

### Errores

Los errores funcionales siguen el contrato de API v2: pueden responder **HTTP 200** con `status: "error"`. La aplicación debe comprobar el JSON de respuesta y no considerar exitoso el pedido sólo por el código HTTP. En un error, `message` aparece en la raíz y no dentro de `body`.

```json
{
    "status": "error",
    "timestamp": "2026-11-30 10:00:00",
    "message": "La cuenta no está disponible para esta integración."
}
```

Si existe una actualización pendiente, la consulta devuelve un error que indica reintentar con la referencia original. La aplicación debe recuperar el [PUT original, con sus mismos datos](put_cuentas_vencimiento.md#reintentos-y-actualizaciones-simultáneas), antes de iniciar otra operación.

[Actualizar el vencimiento de una cuenta](put_cuentas_vencimiento.md) · [Volver al índice](README.md)
