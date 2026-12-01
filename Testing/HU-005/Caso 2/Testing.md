# HU-005 — CASO 2

**Historia de usuario:** HU-005: Gestionar los contactos de emergencia del paciente

**Escenario:** Datos inválidos (nombre del contacto vacío)

**Endpoint(s):**

- `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Resultado esperado:** 400 Bad Request

**Resultado obtenido:** 400 Bad Request ✅ Aprobado

---

## Prueba

**Endpoint:** `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "contactos": [
    {
      "nombre": "",
      "parentesco": "Madre",
      "telefono": "3012366234"
    }
  ]
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_15-11-2026_124223_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El campo 'nombre' es obligatorio o muy corto",
  "data": null,
  "success": false
}
```

