# HU-006 — CASO 4

**Historia de usuario:** HU-006: Crear el perfil de un profesional de la salud y validar su licencia (RETHUS)

**Escenario:** Profesional no habilitado en RETHUS

**Endpoint(s):**

- `POST /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/validacion-rethus`

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/validacion-rethus`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "numero_documento": "91234567",
  "tarjeta_profesional": "TP-INHABILITADA"
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<Captura de pantalla_15-11-2026_145711_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El profesional no se encuentra habilitado en RETHUS",
  "data": null,
  "success": false
}
```

