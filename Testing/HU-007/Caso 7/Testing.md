# HU-007 — CASO 7

**Historia de usuario:** HU-007: Asignar sedes y definir la jornada laboral de un profesional

**Escenario:** Falla del servicio al registrar la asignación o la jornada

**Endpoint(s):**

- `PUT /api/v1/profesionales/falla-db/jornada-laboral`

**Resultado esperado:** 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable ✅ Aprobado

---

## Prueba

_profesional_id = falla-db (simula falla de base de datos)._

**Endpoint:** `PUT /api/v1/profesionales/falla-db/jornada-laboral`

**Autenticación:** (no visible en la captura)

_Request body:_

```json
(ver captura)
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_19-11-2026_12632_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar la asignación o la jornada del profesional",
  "data": null,
  "success": false
}
```

