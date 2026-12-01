# HU-006 — CASO 1

**Historia de usuario:** HU-006: Crear el perfil de un profesional de la salud y validar su licencia (RETHUS)

**Escenario:** Creación exitosa del perfil del profesional

**Endpoint(s):**

- `POST /api/v1/profesionales/`

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098776652",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-123856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 201 Created_

![Evidencia](<Captura de pantalla_15-11-2026_144414_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Crear un perfil de un profesional de la salud",
  "data": {
    "profesional_id": "2bae0a8e-c92a-4bd4-854c-6f59405670c6",
    "usuario_creado": true,
    "estado": "PENDIENTE_VALIDACION"
  },
  "success": true
}
```

