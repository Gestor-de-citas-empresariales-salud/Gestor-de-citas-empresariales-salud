# HU-001 — CASO 4

**Historia de usuario:** HU-001: Registrar los datos de un paciente

**Escenario:** Paciente menor de edad: sin tutor y con tutor vinculado

**Endpoint(s):**

- `POST /api/v1/pacientes/`

**Resultado esperado:** 422 Unprocessable Content / 201 Created

**Resultado obtenido:** 422 Unprocessable Content / 201 Created ✅ Aprobado

---

## Prueba 1 de 2

_Menor de edad sin adulto responsable (tutor_id vacío)._

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098765435",
  "nombres": "Laura",
  "apellidos": "Gómez Ríos",
  "fecha_nacimiento": "2025-04-12",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 27 # 10-15",
  "password": "********",
  "tutor_id": ""
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<Captura de pantalla_12-11-2026_165049_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El paciente menor de edad debe estar vinculado a un adulto responsable",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Menor de edad vinculado a un tutor._

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "98765435",
  "nombres": "Lalis",
  "apellidos": "Gómez Ríos",
  "fecha_nacimiento": "2025-04-12",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 27 # 10-15",
  "password": "********",
  "tutor_id": "10987776542"
}
```

_Response body: 201 Created_

![Evidencia](<Captura de pantalla_12-11-2026_165125_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Registrar los datos de un paciente",
  "data": {
    "paciente_id": "9be8be86-1a81-45d2-9426-883c9af942d8",
    "numero_documento": "98765435",
    "nombres": "Lalis",
    "apellidos": "Gómez Ríos",
    "token_inicial": "eyJhbGciOi..."
  },
  "success": true
}
```

