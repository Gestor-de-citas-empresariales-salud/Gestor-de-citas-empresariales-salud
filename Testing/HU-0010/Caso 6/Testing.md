# HU-010 — CASO 6

**Historia de usuario:** HU-010: Parametrizar duración base, requisitos previos y tarifa base de una especialidad

**Escenario:** Tarifa base inválida (cero y negativa)

**Endpoint(s):**

- `PUT /api/v1/especialidades/1/tarifa-base`

**Resultado esperado:** 422 Unprocessable Content / 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content / 422 Unprocessable Content ✅ Aprobado

---

## Prueba 1 de 2

_Valor igual a cero._

**Endpoint:** `PUT /api/v1/especialidades/1/tarifa-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "valor": 0,
  "moneda": "COP"
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<Captura de pantalla_22-11-2026_85821_127.0.0.1.jpeg>)

```json
{
  "mensaje": "La tarifa base debe ser mayor a cero",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Valor negativo._

**Endpoint:** `PUT /api/v1/especialidades/1/tarifa-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "valor": -98000,
  "moneda": "COP"
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<Captura de pantalla_22-11-2026_85843_127.0.0.1.jpeg>)

```json
{
  "mensaje": "La tarifa base debe ser mayor a cero",
  "data": null,
  "success": false
}
```

