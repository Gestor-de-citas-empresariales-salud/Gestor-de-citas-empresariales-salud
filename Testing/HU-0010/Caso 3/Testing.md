# HU-010 — CASO 3

**Historia de usuario:** HU-010: Parametrizar duración base, requisitos previos y tarifa base de una especialidad

**Escenario:** Establecimiento exitoso de la tarifa base

**Endpoint(s):**

- `PUT /api/v1/especialidades/1/tarifa-base`

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅ Aprobado

---

## Prueba

**Endpoint:** `PUT /api/v1/especialidades/1/tarifa-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "valor": 35000,
  "moneda": "COP"
}
```

_Response body: 200 OK_

![Evidencia](<Captura de pantalla_22-11-2026_85320_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Establecer una tarifa base para el copago",
  "data": {
    "especialidad_id": 1,
    "tarifa_base": 35000,
    "moneda": "COP"
  },
  "success": true
}
```

