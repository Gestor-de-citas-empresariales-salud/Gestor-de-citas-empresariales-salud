# HU-010 — CASO 5

**Historia de usuario:** HU-010: Parametrizar duración base, requisitos previos y tarifa base de una especialidad

**Escenario:** Duración inferior al mínimo para consultas de primera vez de alta complejidad

**Endpoint(s):**

- `PUT /api/v1/especialidades/4/duracion-base`

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅ Aprobado

---

## Prueba

**Endpoint:** `PUT /api/v1/especialidades/4/duracion-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "minutos": 10
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<Captura de pantalla_22-11-2026_85714_127.0.0.1.jpeg>)

```json
{
  "mensaje": "La duración mínima para consultas de primera vez de alta complejidad es 40 minutos",
  "data": null,
  "success": false
}
```

