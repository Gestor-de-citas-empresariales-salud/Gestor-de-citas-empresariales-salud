# HU-005 — CASO 1

**Historia de usuario:** HU-005: Gestionar los contactos de emergencia del paciente

**Escenario:** Registro exitoso de un contacto de emergencia

**Endpoint(s):**

- `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅ Aprobado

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
      "telefono": "3012366234"
    }
  ]
}
```

_Response body: 200 OK_

![Evidencia](<Captura de pantalla_15-11-2026_124119_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Gestionar los contactos de emergencia del paciente",
  "data": {
    "paciente_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
    "total_contactos": 1,
    "contactos": [
      {
        "contacto_id": 501,
        "nombre": "Marge",
        "parentesco": "Madre",
        "telefono": "3012366234"
      }
    ]
  },
  "success": true
}
```

