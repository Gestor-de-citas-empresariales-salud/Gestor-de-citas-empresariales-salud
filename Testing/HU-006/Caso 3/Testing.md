# HU-006 — CASO 3

**Historia de usuario:** HU-006: Crear el perfil de un profesional de la salud y validar su licencia (RETHUS)

**Escenario:** Datos inválidos (número de documento vacío)

**Endpoint(s):**

- `POST /api/v1/profesionales/`

**Resultado esperado:** 400 Bad Request

**Resultado obtenido:** 400 Bad Request ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-123856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_15-11-2026_14516_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El campo 'numero_documento' es obligatorio o muy corto",
  "data": null,
  "success": false
}
```

