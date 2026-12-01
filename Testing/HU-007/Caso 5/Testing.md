# HU-007 — CASO 5

**Historia de usuario:** HU-007: Asignar sedes y definir la jornada laboral de un profesional

**Escenario:** Profesional que supera el máximo de 160 horas mensuales

**Endpoint(s):**

- `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅ Aprobado

---

## Prueba

_Se envían varios bloques repetidos (dia_semana 1, 7:00 a 17:00)._

**Endpoint:** `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "bloques": [
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    }
  ]
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<Captura de pantalla_19-11-2026_12052_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El profesional supera el máximo de 160 horas mensuales",
  "data": null,
  "success": false
}
```

