# HU-007 — CASO 6

**Historia de usuario:** HU-007: Asignar sedes y definir la jornada laboral de un profesional

**Escenario:** Sin permisos (403) y sin autenticación (401)

**Endpoint(s):**

- `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Resultado esperado:** 403 Forbidden / 401 Unauthorized

**Resultado obtenido:** 403 Forbidden / 401 Unauthorized ✅ Aprobado

---

## Prueba 1 de 2

_Mismo body del Caso 5._

**Endpoint:** `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Autenticación:** (no visible en la captura)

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

_Response body: 403 Forbidden_

![Evidencia](<Captura de pantalla_19-11-2026_12511_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Mismo body del Caso 5._

**Endpoint:** `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Autenticación:** Sin encabezado `Authorization` (sin token)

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

_Response body: 401 Unauthorized_

![Evidencia](<Captura de pantalla_19-11-2026_12532_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

