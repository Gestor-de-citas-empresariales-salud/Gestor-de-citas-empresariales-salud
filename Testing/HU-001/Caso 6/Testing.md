# HU-001 — CASO 6

**Historia de usuario:** HU-001: Registrar los datos de un paciente

**Escenario:** Falla del servicio al registrar el paciente

**Endpoint(s):**

- `POST /api/v1/pacientes/`

**Resultado esperado:** 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** `Authorization: Bearer swd4`

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "9999999999",
  "nombres": "Jimena",
  "apellidos": "Gómez Ríos",
  "fecha_nacimiento": "1995-04-12",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 27 # 10-15",
  "password": "********",
  "tutor_id": "1098776542"
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_12-11-2026_17524_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar el paciente",
  "data": null,
  "success": false
}
```

