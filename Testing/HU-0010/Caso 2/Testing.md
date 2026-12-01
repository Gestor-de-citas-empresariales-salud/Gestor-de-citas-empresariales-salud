# HU-010 — CASO 2

**Historia de usuario:** HU-010: Parametrizar duración base, requisitos previos y tarifa base de una especialidad

**Escenario:** Parametrización exitosa de requisitos previos

**Endpoint(s):**

- `PUT /api/v1/especialidades/1/requisitos-previos`

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅ Aprobado

---

## Prueba

**Endpoint:** `PUT /api/v1/especialidades/1/requisitos-previos`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "texto": "Asistir con 8 horas de ayuno y traer exámenes previos."
}
```

_Response body: 200 OK_

![Evidencia](<Captura de pantalla_22-11-2026_85145_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Parametrizar requisitos previos o preparación",
  "data": {
    "especialidad_id": 1,
    "requisitos_registrados": true
  },
  "success": true
}
```

