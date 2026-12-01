# HU-005 — CASO 6

**Historia de usuario:** HU-005: Gestionar los contactos de emergencia del paciente

**Escenario:** Falla del servicio al registrar los contactos

**Endpoint(s):**

- `PUT /api/v1/pacientes/falla-db/contactos-emergencia`

**Resultado esperado:** 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable ✅ Aprobado

---

## Prueba

_paciente_id = falla-db (simula falla de base de datos)._

**Endpoint:** `PUT /api/v1/pacientes/falla-db/contactos-emergencia`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "contactos": [
    {
      "nombre": "Marge",
      "parentesco": "Madre",
      "telefono": "3012366234"
    }
  ]
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_15-11-2026_124756_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar los contactos de emergencia",
  "data": null,
  "success": false
}
```

