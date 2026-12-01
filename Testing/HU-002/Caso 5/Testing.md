# HU-002 — CASO 5

**Historia de usuario:** HU-002: Modificar los datos de contacto de un paciente

**Escenario:** Sin autenticación (401) y sin permisos (403)

**Endpoint(s):**

- `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Resultado esperado:** 401 Unauthorized / 403 Forbidden

**Resultado obtenido:** 401 Unauthorized / 403 Forbidden ✅ Aprobado

---

## Prueba 1 de 2

_Sin token de autenticación._

**Endpoint:** `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "email": "user@example.com",
  "telefono": "3153045672",
  "direccion": "string"
}
```

_Response body: 401 Unauthorized_

![Evidencia](<Captura de pantalla_14-11-2026_82230_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Token sin permisos._

**Endpoint:** `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "email": "user@example.com",
  "telefono": "3153045672",
  "direccion": "string"
}
```

_Response body: 403 Forbidden_

![Evidencia](<Captura de pantalla_14-11-2026_82312_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

