# HU-001 — CASO 3

**Historia de usuario:** HU-001: Registrar los datos de un paciente

**Escenario:** Paciente duplicado (documento ya registrado)

**Endpoint(s):**

- `POST /api/v1/pacientes/`

**Resultado esperado:** 409 Conflict

**Resultado obtenido:** 409 Conflict ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098765432",
  "nombres": "Marcela",
  "apellidos": "Pedraza Orozco",
  "fecha_nacimiento": "1996-02-8",
  "genero_id": 2,
  "email": "Marce@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 25 # 10-15",
  "password": "********"
}
```

_Response body: 409 Conflict_

![Evidencia](<Captura de pantalla_12-11-2026_162854_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Ya existe un paciente registrado con el documento indicado",
  "data": null,
  "success": false
}
```

