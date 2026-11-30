### Descripción

Establece una fecha exacta de vencimiento para la licencia de una cuenta administrada por un reseller. Permite mantener, extender o acortar la fecha, incluso hacia el pasado.

Es una operación independiente: **no requiere una factura, un cobro ni un abono**. No emite comprobantes, no registra pagos, no cancela ni consulta deuda y no reactiva cuentas con bajas o restricciones administrativas. Acortar el vencimiento puede anticipar los avisos y restricciones de acceso existentes.

### URL

`https://cianbox.org/{reseller}/api/v2/cuentas/vencimiento`

`{reseller}` identifica a la cuenta emisora de la integración. El campo `cuenta` del JSON identifica a la cuenta cuyo vencimiento se desea actualizar.

### Método: PUT

### Requisitos de acceso

Utiliza HTTPS y autenticación de API v2 normal. El permiso para consultar y actualizar vencimientos de cuentas debe ser otorgado por **Cianbox**. **No requiere API Premium.** La aplicación sólo puede operar sobre cuentas propias del reseller que no tengan restricciones administrativas. Consultar los [requisitos de acceso completos](get_cuentas_vencimiento.md#requisitos-de-acceso).

### Parámetros vía URL

| Parámetro | Requerido | Descripción |
| --- | --- | --- |
| `access_token` | Sí | Token de acceso válido de la integración del reseller. |

### Parámetros vía JSON

Enviar un objeto JSON con `Content-Type: application/json`. El cuerpo completo admite hasta **8 KiB**. Los cuatro campos son obligatorios y deben enviarse como cadenas de texto.

| Campo | Requerido | Descripción |
| --- | --- | --- |
| `cuenta` | Sí | Identificador de la cuenta destinataria, de 1 a 80 caracteres: letras, números, guion o guion bajo. |
| `fecha_vencimiento_licencia` | Sí | Fecha deseada en formato `YYYY-MM-DD`, válida entre los años 1000 y 9999. No admite `null` ni una cadena vacía para quitar el vencimiento. |
| `referencia` | Sí | Identificador de la operación generado por la aplicación: de 1 a 100 caracteres entre `A-Z`, `a-z`, `0-9`, `.`, `_`, `:`, `-`. Debe ser único dentro del reseller, incluso entre aplicaciones y usuarios distintos. |
| `version` | Sí | Valor devuelto por la [consulta del vencimiento](get_cuentas_vencimiento.md). Protege contra cambios ocurridos después de la consulta. En un reintento se conserva la versión de la solicitud original. |

El servidor aplica la fecha completa recibida: no calcula el día del mes, no suma períodos y no utiliza la periodicidad del abono. Las fechas de los ejemplos son ilustrativas.

### Paso a paso

1. Consultar el vencimiento mediante GET y conservar la `version` recibida.
2. Definir la fecha deseada y generar una `referencia` nueva para la operación.
3. Guardar los cuatro campos de la solicitud antes de enviarla, para poder repetirla si se pierde la respuesta.
4. Enviar el PUT y verificar `status` en el JSON de respuesta.
5. Ante una respuesta perdida o un fallo parcial, seguir las reglas de [reintentos](#reintentos-y-actualizaciones-simultáneas).

### Ejemplo

Este ejemplo utiliza la versión de la respuesta GET documentada. En una integración real debe reemplazarse por la versión obtenida al consultar esa cuenta.

```bash
curl --request PUT \
  --header 'Content-Type: application/json' \
  --data '{
    "cuenta": "cuenta_ejemplo",
    "fecha_vencimiento_licencia": "2026-12-01",
    "referencia": "vencimiento-123",
    "version": "d18f21f55462a14aabd4e345700cf38dd29f6b22540bb1b553e0608fb4db990b"
  }' \
  'https://cianbox.org/reseller_ejemplo/api/v2/cuentas/vencimiento?access_token=TOKEN_DE_ACCESO'
```

### Respuesta

El éxito confirma que el vencimiento efectivo de la licencia y el del catálogo de cuentas quedaron en la fecha solicitada. La operación registra la aplicación y el usuario autenticados, la cuenta, las fechas anteriores, la fecha solicitada, la referencia y el resultado.

```json
{
    "status": "ok",
    "scheme": "https",
    "host": "cianbox.org",
    "account": "reseller_ejemplo",
    "module": "cbx_cuentas",
    "method": "PUT",
    "timestamp": "2026-11-30 10:01:00",
    "body": {
        "status": "ok",
        "cuenta": "cuenta_ejemplo",
        "referencia": "vencimiento-123",
        "fecha_anterior": "2026-11-05",
        "fecha_vencimiento_licencia": "2026-12-01",
        "version": "c0c82b72a5177823de593871d2cd92ecba3c7e73baabb179afa17800809e520e",
        "repetida": false
    }
}
```

| Campo de `body` | Descripción |
| --- | --- |
| `status` | `ok` cuando la operación se completa. |
| `cuenta` | Cuenta destinataria. |
| `referencia` | Referencia enviada por la aplicación. |
| `fecha_anterior` | Vencimiento efectivo de la licencia antes de iniciar la operación, o `null` si no estaba configurado. |
| `fecha_vencimiento_licencia` | Fecha solicitada y confirmada, en formato `YYYY-MM-DD`. |
| `version` | Versión resultante de la operación. Para una operación posterior, consultar nuevamente GET y utilizar su versión actual. |
| `repetida` | `true` si esa referencia ya había sido aplicada; se devuelve su resultado original sin volver a modificar la cuenta. |

### Errores

Los errores funcionales siguen el contrato habitual de API v2: pueden responder **HTTP 200** con `status: "error"`. La aplicación debe comprobar el JSON y no basarse únicamente en el código HTTP. No se devuelven códigos HTTP 409 o 403 para distinguir los conflictos o los permisos del recurso.

```json
{
    "status": "error",
    "timestamp": "2026-11-30 10:01:00",
    "message": "La cuenta cambió. Consulte su versión actual antes de enviar otra operación."
}
```

| Situación | Acción de la aplicación |
| --- | --- |
| Token inválido o vencido | Obtener un token válido. Si se estaba reintentando una operación, conservar sus cuatro campos originales. |
| Permiso deshabilitado, usuario sin acceso o integración no vigente | Revisar la integración y su permiso; obtener un token por sí solo no habilita la operación. |
| Cuenta ajena al reseller o con restricciones administrativas | Corregir la cuenta o solicitar revisión administrativa. El endpoint no elimina esas restricciones. |
| JSON, fecha, referencia o versión inválidos | Corregir la solicitud. No se puede enviar una fecha inexistente, `null` ni un formato distinto de `YYYY-MM-DD`. |
| La cuenta cambió desde el GET | Consultar nuevamente y decidir si corresponde enviar una nueva operación, con una referencia nueva y la versión actual. |
| La referencia ya identifica una solicitud con otros datos | Recuperar los datos originales para reintentar, o usar otra referencia para una operación nueva. |
| Otra operación está en curso o la respuesta se perdió | Reintentar con los mismos datos, según las reglas siguientes. |

### Reintentos y actualizaciones simultáneas

- Un reintento debe conservar exactamente **`cuenta`, `fecha_vencimiento_licencia`, `referencia` y `version`**. Puede renovarse el `access_token` sin cambiar esos datos.
- Una referencia ya aplicada devuelve `repetida: true` y su resultado original. No vuelve a escribir el vencimiento ni deshace modificaciones posteriores. Para conocer el estado actual, utilizar GET.
- Si una escritura quedó parcialmente aplicada, el mismo PUT permite recuperar y completar la sincronización. No se debe cambiar la referencia ni reemplazar la versión original por una nueva para intentar resolver ese fallo.
- Mientras haya una actualización pendiente para la cuenta, se rechazan nuevas operaciones y la consulta informa esa situación. Primero debe recuperarse la solicitud original.
- Si durante un fallo pendiente se modificaron las fechas a valores diferentes de los originales y de los solicitados, se requiere revisión administrativa. No debe forzarse una operación nueva.

### Convivencia con Abonos

La API puede usarse junto con el módulo Abonos y con la edición manual de vencimientos. No es necesario dejar de utilizar Abonos ni vincular una factura para usar este recurso.

Cuando corresponde ejecutar la actualización automática al registrar un cobro, ésta conserva su cálculo habitual, pero **no acorta vencimientos**: si la fecha calculada es posterior a ambas fechas guardadas, actualiza ambas; si coincide con una y supera a la otra, completa sólo la atrasada. Si cualquiera de las dos ya es posterior a la calculada, conserva ambas. Por lo tanto, un cobro puede extender una fecha establecida previamente por API. Una operación API pendiente impide que el cobro interfiera con su recuperación.

Un administrador de la cuenta reseller puede activar o desactivar ese automatismo mediante **03020 — Actualizar vencimientos de licencias al registrar cobros**, en **Configuración → Sistema → Caja**. Su valor predeterminado es **Sí** y los cambios quedan registrados en la auditoría. Elegir **No** conserva el registro de los cobros y permite seguir actualizando fechas por API o manualmente. La opción controla el automatismo de los nuevos cobros: no modifica fechas ya guardadas ni agrega actualización de vencimientos a otros circuitos.

Si falla la actualización automática del vencimiento al guardar un cobro, el cobro se conserva y se informa una advertencia; no debe registrarse otro recibo para repetir el pago.

[Consultar el vencimiento de una cuenta](get_cuentas_vencimiento.md) · [Volver al índice](README.md)
