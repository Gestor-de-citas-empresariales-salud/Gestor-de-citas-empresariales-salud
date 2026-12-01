# HU-009 — CASO 7

**Historia de usuario:** HU-009: Crear especialidades y asociar códigos CUPS

**Escenario:** Falla del servicio al asociar CUPS y al crear la especialidad

**Endpoint(s):**

- `POST /api/v1/especialidades/`
- `POST /api/v1/especialidades/99999999/cups`

**Resultado esperado:** 503 Service Unavailable / 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable / 503 Service Unavailable ✅ Aprobado

---

## Prueba 1 de 2

_especialidad_id = 99999999 (simula falla del servicio)._

**Endpoint:** `POST /api/v1/especialidades/99999999/cups`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigos_cups": [
    "890281",
    "890381"
  ]
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_19-11-2026_143736_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar la especialidad",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Falla al registrar la especialidad._

**Endpoint:** `POST /api/v1/especialidades/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "nombre": "(ver captura)",
  "descripcion": "Atención cardiovascular",
  "alta_complejidad": true
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_19-11-2026_144259_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar la especialidad",
  "data": null,
  "success": false
}
```

