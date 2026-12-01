# HU-010 — CASO 7

**Historia de usuario:** HU-010: Parametrizar duración base, requisitos previos y tarifa base de una especialidad

**Escenario:** Sin autenticación (401) y sin permisos (403)

**Endpoint(s):**

- `PUT /api/v1/especialidades/1/duracion-base`

**Resultado esperado:** 401 Unauthorized / 403 Forbidden

**Resultado obtenido:** 401 Unauthorized / 403 Forbidden ✅ Aprobado

---

## Prueba 1 de 2

_Sin token de autenticación._

**Endpoint:** `PUT /api/v1/especialidades/1/duracion-base`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "minutos": 40
}
```

_Response body: 401 Unauthorized_

![Evidencia](<Captura de pantalla_22-11-2026_84619_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Token sin permisos._

**Endpoint:** `PUT /api/v1/especialidades/1/duracion-base`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "minutos": 40
}
```

_Response body: 403 Forbidden_

![Evidencia](<Captura de pantalla_22-11-2026_84642_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

