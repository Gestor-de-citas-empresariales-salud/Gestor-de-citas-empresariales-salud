# HU-002 — CASO 6

**Historia de usuario:** HU-002: Modificar los datos de contacto de un paciente

**Escenario:** Falla del servicio al actualizar los datos de contacto

**Endpoint(s):**

- `PATCH /api/v1/pacientes/falla-db/contacto`

**Resultado esperado:** 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable ✅ Aprobado

---

## Prueba

_paciente_id = falla-db (simula falla de base de datos)._

**Endpoint:** `PATCH /api/v1/pacientes/falla-db/contacto`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "email": "user@example.com",
  "telefono": "3153045672",
  "direccion": "string"
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_14-11-2026_82633_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible actualizar los datos de contacto",
  "data": null,
  "success": false
}
```

