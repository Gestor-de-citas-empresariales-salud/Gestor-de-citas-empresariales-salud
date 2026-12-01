# HU-002 — CASO 4

**Historia de usuario:** HU-002: Modificar los datos de contacto de un paciente

**Escenario:** Conflicto: el paciente ya tiene una dirección primaria de residencia

**Endpoint(s):**

- `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Resultado esperado:** 409 Conflict

**Resultado obtenido:** 409 Conflict ✅ Aprobado

---

## Prueba

**Endpoint:** `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Autenticación:** `Authorization: Bearer dedfeefe`

_Request body:_

```json
{
  "email": "user@example.com",
  "telefono": "string",
  "direccion": "Cra 27 # 10-15"
}
```

_Response body: 409 Conflict_

![Evidencia](<Captura de pantalla_14-11-2026_82026_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El paciente ya tiene una dirección primaria de residencia registrada",
  "data": null,
  "success": false
}
```

