# HU-005 — CASO 4

**Historia de usuario:** HU-005: Gestionar los contactos de emergencia del paciente

**Escenario:** Teléfono del contacto con formato inválido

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
      "nombre": "Marge",
      "parentesco": "Madre",
      "telefono": "mnh"
    }
  ]
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_15-11-2026_124529_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El teléfono del contacto no tiene un formato válido",
  "data": null,
  "success": false
}
```

