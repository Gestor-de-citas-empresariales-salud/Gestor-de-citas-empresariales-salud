# HU-006 — CASO 6

**Historia de usuario:** HU-006: Crear el perfil de un profesional de la salud y validar su licencia (RETHUS)

**Escenario:** Sin autenticación (401) y sin permisos (403)

**Endpoint(s):**

- `POST /api/v1/profesionales/`

**Resultado esperado:** 401 Unauthorized / 403 Forbidden

**Resultado obtenido:** 401 Unauthorized / 403 Forbidden ✅ Aprobado

---

## Prueba 1 de 2

_Sin token de autenticación._

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 8,
  "numero_documento": "10987766521",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-523856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 401 Unauthorized_

![Evidencia](<Captura de pantalla_15-11-2026_145822_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Token sin permisos._

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "tipo_documento_id": 8,
  "numero_documento": "10987766521",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-523856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 403 Forbidden_

![Evidencia](<Captura de pantalla_15-11-2026_145929_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

