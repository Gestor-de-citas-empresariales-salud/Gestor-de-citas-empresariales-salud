# HU-002 — CASO 1

**Historia de usuario:** HU-002: Modificar los datos de contacto de un paciente

**Escenario:** Actualización exitosa de los datos de contacto

**Endpoint(s):**

- `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅ Aprobado

---

## Prueba

**Endpoint:** `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Autenticación:** `Authorization: Bearer dedfeefe`

_Request body:_

```json
{
  "email": "lalis@correo.com",
  "telefono": "3003312213",
  "direccion": "string"
}
```

_Response body: 200 OK_

![Evidencia](<Captura de pantalla_14-11-2026_8113_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Modificar un contacto",
  "data": {
    "paciente_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
    "email": "lalis@correo.com",
    "telefono": "3003312213",
    "direccion": "Cra 27 # 10-15",
    "fecha_actualizacion": "2026-11-14T08:10:12.538709"
  },
  "success": true
}
```

