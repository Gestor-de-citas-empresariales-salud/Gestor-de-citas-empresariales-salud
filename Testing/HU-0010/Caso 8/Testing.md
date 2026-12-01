# HU-010 — CASO 8

**Historia de usuario:** HU-010: Parametrizar duración base, requisitos previos y tarifa base de una especialidad

**Escenario:** Falla del servicio al actualizar los parámetros de la especialidad

**Endpoint(s):**

- `PUT /api/v1/especialidades/99999999/duracion-base`

**Resultado esperado:** 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable ✅ Aprobado

---

## Prueba

_especialidad_id = 99999999 (simula falla del servicio)._

**Endpoint:** `PUT /api/v1/especialidades/99999999/duracion-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "minutos": 40
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_22-11-2026_84914_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible actualizar los parámetros de la especialidad",
  "data": null,
  "success": false
}
```

