# HU-002 — CASO 3

**Historia de usuario:** HU-002: Modificar los datos de contacto de un paciente

**Escenario:** Paciente no encontrado

**Endpoint(s):**

- `PATCH /api/v1/pacientes/1/contacto`

**Resultado esperado:** 404 Not Found

**Resultado obtenido:** 404 Not Found ✅ Aprobado

---

## Prueba

_paciente_id = 1 (no existe)._

**Endpoint:** `PATCH /api/v1/pacientes/1/contacto`

**Autenticación:** `Authorization: Bearer dedfeefe`

_Request body:_

```json
{
  "email": "marta@orreo.com",
  "telefono": "3098765432",
  "direccion": "Cll 54 86-23"
}
```

_Response body: 404 Not Found_

![Evidencia](<Captura de pantalla_14-11-2026_81714_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No se encontró el paciente indicado",
  "data": null,
  "success": false
}
```

