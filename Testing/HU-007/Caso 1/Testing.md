# HU-007 — CASO 1

**Historia de usuario:** HU-007: Asignar sedes y definir la jornada laboral de un profesional

**Escenario:** Asignación exitosa de una sede al profesional

**Endpoint(s):**

- `POST /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/sedes`

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/sedes`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "sede_id": 3
}
```

_Response body: 201 Created_

![Evidencia](<Captura de pantalla_19-11-2026_114853_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Asignar sedes/consultorios al profesional",
  "data": {
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "sede_id": 3,
    "asignada": true
  },
  "success": true
}
```

