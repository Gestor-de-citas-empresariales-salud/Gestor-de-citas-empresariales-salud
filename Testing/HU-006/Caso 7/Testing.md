# HU-006 — CASO 7

**Historia de usuario:** HU-006: Crear el perfil de un profesional de la salud y validar su licencia (RETHUS)

**Escenario:** Falla del servicio al registrar el profesional y al consultar RETHUS

**Endpoint(s):**

- `POST /api/v1/profesionales/`
- `POST /api/v1/profesionales/falla-externa/validacion-rethus`

**Resultado esperado:** 503 Service Unavailable / 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable / 503 Service Unavailable ✅ Aprobado

---

## Prueba 1 de 2

_Falla al registrar el profesional._

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "tipo_documento_id": 8,
  "numero_documento": "99999999",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-523856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_15-11-2026_1521_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar el profesional",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_profesional_id = falla-externa (simula falla del servicio RETHUS)._

**Endpoint:** `POST /api/v1/profesionales/falla-externa/validacion-rethus`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "numero_documento": "169877654",
  "tarjeta_profesional": "TP-45666"
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_15-11-2026_15330_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible consultar el servicio RETHUS",
  "data": null,
  "success": false
}
```

