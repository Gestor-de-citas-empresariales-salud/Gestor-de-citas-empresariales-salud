# HU-001 — CASO 1

**Historia de usuario:** HU-001: Registrar los datos de un paciente

**Escenario:** Registro exitoso de un paciente adulto

**Endpoint(s):**

- `POST /api/v1/pacientes/`

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098768432",
  "nombres": "Laura",
  "apellidos": "Pedraza Orozco",
  "fecha_nacimiento": "1996-02-8",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 25 # 10-15",
  "password": "********"
}
```

_Response body: 201 Created_

![Evidencia](<Captura de pantalla_12-11-2026_162351_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Registrar los datos de un paciente",
  "data": {
    "paciente_id": "52804bbb-ea92-43e0-90b6-a260b3fdc8b2",
    "numero_documento": "1098768432",
    "nombres": "Laura",
    "apellidos": "Pedraza Orozco",
    "token_inicial": "eyJhbGciOi..."
  },
  "success": true
}
```

