# HU-005 — CASO 3

**Historia de usuario:** HU-005: Gestionar los contactos de emergencia del paciente

**Escenario:** Se supera el número máximo de contactos permitidos

**Endpoint(s):**

- `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅ Aprobado

---

## Prueba

_Se envían 3 contactos._

**Endpoint:** `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "contactos": [
    {
      "nombre": "Marge",
      "parentesco": "Madre",
      "telefono": "3012366234"
    },
    {
      "nombre": "Homer",
      "parentesco": "Padre",
      "telefono": "3002366234"
    },
    {
      "nombre": "Bart",
      "parentesco": "Hermano",
      "telefono": "3022366234"
    }
  ]
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<Captura de pantalla_15-11-2026_124425_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Se superó el número máximo de contactos de emergencia permitidos",
  "data": null,
  "success": false
}
```

