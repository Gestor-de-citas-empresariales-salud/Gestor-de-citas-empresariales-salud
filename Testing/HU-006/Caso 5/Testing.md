# HU-006 — CASO 5

**Historia de usuario:** HU-006: Crear el perfil de un profesional de la salud y validar su licencia (RETHUS)

**Escenario:** Conflicto: tarjeta profesional ya registrada

**Endpoint(s):**

- `POST /api/v1/profesionales/`

**Resultado esperado:** 409 Conflict

**Resultado obtenido:** 409 Conflict ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "tipo_documento_id": 8,
  "numero_documento": "1098776651",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-223856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 409 Conflict_

![Evidencia](<Captura de pantalla_15-11-2026_145331_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Ya existe un profesional con esa tarjeta profesional",
  "data": null,
  "success": false
}
```

