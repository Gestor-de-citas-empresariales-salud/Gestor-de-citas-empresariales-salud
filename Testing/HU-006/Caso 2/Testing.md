# HU-006 — CASO 2

**Historia de usuario:** HU-006: Crear el perfil de un profesional de la salud y validar su licencia (RETHUS)

**Escenario:** Validación RETHUS exitosa (profesional habilitado)

**Endpoint(s):**

- `POST /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/validacion-rethus`

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/validacion-rethus`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "numero_documento": "91234567",
  "tarjeta_profesional": "TP-123456"
}
```

_Response body: 200 OK_

![Evidencia](<Captura de pantalla_15-11-2026_144942_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Validar la licencia médica del profesional (RETHUS)",
  "data": {
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "estado_rethus": "HABILITADO",
    "codigo_verificacion": "RTH-889900",
    "activo": true
  },
  "success": true
}
```

