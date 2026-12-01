# HU-007 — CASO 2

**Historia de usuario:** HU-007: Asignar sedes y definir la jornada laboral de un profesional

**Escenario:** Definición exitosa de la jornada laboral

**Endpoint(s):**

- `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅ Aprobado

---

## Prueba

**Endpoint:** `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "bloques": [
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "12:00"
    }
  ]
}
```

_Response body: 200 OK_

![Evidencia](<Captura de pantalla_19-11-2026_115937_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Definir una jornada laboral",
  "data": {
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "horas_semanales": 5,
    "agenda_notificada": true
  },
  "success": true
}
```

