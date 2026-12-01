# HU-005 — CASO 5

**Historia de usuario:** HU-005: Gestionar los contactos de emergencia del paciente

**Escenario:** Sin autenticación (token inválido o ausente)

**Endpoint(s):**

- `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Resultado esperado:** 401 Unauthorized / 401 Unauthorized

**Resultado obtenido:** 401 Unauthorized / 401 Unauthorized ✅ Aprobado

---

## Prueba 1 de 2

_Sin token de autenticación (primera ejecución)._

**Endpoint:** `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Autenticación:** Sin encabezado `Authorization` (sin token)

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

_Response body: 401 Unauthorized_

![Evidencia](<Captura de pantalla_15-11-2026_124618_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Sin token de autenticación (segunda ejecución)._

**Endpoint:** `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Autenticación:** Sin encabezado `Authorization` (sin token)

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

_Response body: 401 Unauthorized_

![Evidencia](<Captura de pantalla_15-11-2026_124657_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

