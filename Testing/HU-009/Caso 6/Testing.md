# HU-009 — CASO 6

**Historia de usuario:** HU-009: Crear especialidades y asociar códigos CUPS

**Escenario:** Sin permisos (403) y sin autenticación (401)

**Endpoint(s):**

- `POST /api/v1/especialidades/`
- `POST /api/v1/especialidades/11/cups`

**Resultado esperado:** 403 Forbidden / 401 Unauthorized

**Resultado obtenido:** 403 Forbidden / 401 Unauthorized ✅ Aprobado

---

## Prueba 1 de 2

_Token sin permisos._

**Endpoint:** `POST /api/v1/especialidades/11/cups`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "codigos_cups": [
    "890281",
    "890381"
  ]
}
```

_Response body: 403 Forbidden_

![Evidencia](<Captura de pantalla_19-11-2026_142126_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Sin token de autenticación._

**Endpoint:** `POST /api/v1/especialidades/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "nombre": "Trauma",
  "descripcion": "Atención general",
  "alta_complejidad": true
}
```

_Response body: 401 Unauthorized_

![Evidencia](<Captura de pantalla_19-11-2026_14228_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

