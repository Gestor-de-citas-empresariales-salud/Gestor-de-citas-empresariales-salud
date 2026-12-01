# HU-002 — CASO 2

**Historia de usuario:** HU-002: Modificar los datos de contacto de un paciente

**Escenario:** Datos inválidos (correo electrónico sin formato válido)

**Endpoint(s):**

- `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Resultado esperado:** 400 Bad Request

**Resultado obtenido:** 400 Bad Request ✅ Aprobado

---

## Prueba

**Endpoint:** `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Autenticación:** `Authorization: Bearer dedfeefe`

_Request body:_

```json
{
  "email": "laliscorreo.com",
  "telefono": "3003312213",
  "direccion": "string"
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_14-11-2026_81442_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Los datos o parámetros proporcionados son inválidos o faltan campos requeridos",
  "data": null,
  "success": false
}
```

