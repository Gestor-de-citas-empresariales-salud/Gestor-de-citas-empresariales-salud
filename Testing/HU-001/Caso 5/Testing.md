# HU-001 — CASO 5

**Historia de usuario:** HU-001: Registrar los datos de un paciente

**Escenario:** Sin autenticación (401) y sin permisos (403)

**Endpoint(s):**

- `POST /api/v1/pacientes/`

**Resultado esperado:** 401 Unauthorized / 403 Forbidden

**Resultado obtenido:** 401 Unauthorized / 403 Forbidden ✅ Aprobado

---

## Prueba 1 de 2

_Sin token de autenticación._

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098765466",
  "nombres": "Laura",
  "apellidos": "Gómez Ríos",
  "fecha_nacimiento": "1995-04-12",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 27 # 10-15",
  "password": "********",
  "tutor_id": "1098776542"
}
```

_Response body: 401 Unauthorized_

![Evidencia](<Captura de pantalla_12-11-2026_165910_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Token sin permisos._

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "10987654366",
  "nombres": "Laura",
  "apellidos": "Gómez Ríos",
  "fecha_nacimiento": "1995-04-12",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 27 # 10-15",
  "password": "********",
  "tutor_id": "1098776542"
}
```

_Response body: 403 Forbidden_

![Evidencia](<Captura de pantalla_12-11-2026_18235_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con los permisos necesarios para realizar esta acción",
  "data": null,
  "success": false
}
```

