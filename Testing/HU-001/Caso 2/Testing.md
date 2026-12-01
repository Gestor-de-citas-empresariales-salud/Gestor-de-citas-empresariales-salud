# HU-001 — CASO 2

**Historia de usuario:** HU-001: Registrar los datos de un paciente

**Escenario:** Datos inválidos (correo electrónico sin formato válido)

**Endpoint(s):**

- `POST /api/v1/pacientes/`

**Resultado esperado:** 400 Bad Request

**Resultado obtenido:** 400 Bad Request ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098768435",
  "nombres": "Marcela",
  "apellidos": "Pedraza Orozco",
  "fecha_nacimiento": "1996-02-8",
  "genero_id": 2,
  "email": "Marcecorreo.com",
  "telefono": "3001234567",
  "direccion": "Cra 25 # 10-15",
  "password": "********"
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_12-11-2026_162714_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Los datos o parámetros proporcionados son inválidos o faltan campos requeridos",
  "data": null,
  "success": false
}
```

