# HU-011 — CASO 6

**Historia de usuario:** HU-011: Registrar sedes físicas y crear consultorios

**Escenario:** Sin autenticación (401) y sin permisos (403)

**Endpoint(s):**

- `POST /api/v1/sedes/`

**Resultado esperado:** 401 Unauthorized / 403 Forbidden

**Resultado obtenido:** 401 Unauthorized / 403 Forbidden ✅ Aprobado

---

## Prueba 1 de 2

_Sin token de autenticación._

**Endpoint:** `POST /api/v1/sedes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "nombre": "Sede Cabecera",
  "direccion": "Cra 33 # 42-10",
  "ciudad": "Bucaramanga",
  "latitud": 7.1193,
  "longitud": -73.1227
}
```

_Response body: 401 Unauthorized_

![Evidencia](<Captura de pantalla_22-11-2026_1015_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Token sin permisos._

**Endpoint:** `POST /api/v1/sedes/`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "nombre": "Sede Cabecera",
  "direccion": "Cra 33 # 42-10",
  "ciudad": "Bucaramanga",
  "latitud": 7.1193,
  "longitud": -73.1227
}
```

_Response body: 403 Forbidden_

![Evidencia](<Captura de pantalla_22-11-2026_10146_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

