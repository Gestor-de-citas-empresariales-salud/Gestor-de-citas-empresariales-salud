# HU-010 — CASO 4

**Historia de usuario:** HU-010: Parametrizar duración base, requisitos previos y tarifa base de una especialidad

**Escenario:** Datos inválidos en la duración base (JSON mal formado y valor no numérico)

**Endpoint(s):**

- `PUT /api/v1/especialidades/1/duracion-base`

**Resultado esperado:** 400 Bad Request / 400 Bad Request

**Resultado obtenido:** 400 Bad Request / 400 Bad Request ✅ Aprobado

---

## Prueba 1 de 2

_JSON mal formado: el campo minutos queda sin valor._

**Endpoint:** `PUT /api/v1/especialidades/1/duracion-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "minutos":
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_22-11-2026_85459_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Error en el campo '16': JSON decode error",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Valor de texto en un campo entero._

**Endpoint:** `PUT /api/v1/especialidades/1/duracion-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "minutos": "mnhg"
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_22-11-2026_85522_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Error en el campo 'minutos': Input should be a valid integer, unable to parse string as an integer",
  "data": null,
  "success": false
}
```

