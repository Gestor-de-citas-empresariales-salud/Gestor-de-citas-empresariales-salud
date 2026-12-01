# HU-009 — CASO 4

**Historia de usuario:** HU-009: Crear especialidades y asociar códigos CUPS

**Escenario:** Conflicto: especialidad con nombre ya existente

**Endpoint(s):**

- `POST /api/v1/especialidades/`

**Resultado esperado:** 409 Conflict

**Resultado obtenido:** 409 Conflict ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/especialidades/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "nombre": "Cardiología",
  "descripcion": "Atención cardiovascular",
  "alta_complejidad": true
}
```

_Response body: 409 Conflict_

![Evidencia](<Captura de pantalla_19-11-2026_141721_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Ya existe una especialidad con ese nombre",
  "data": null,
  "success": false
}
```

