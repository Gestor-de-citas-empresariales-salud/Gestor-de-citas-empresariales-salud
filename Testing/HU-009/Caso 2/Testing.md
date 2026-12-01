# HU-009 — CASO 2

**Historia de usuario:** HU-009: Crear especialidades y asociar códigos CUPS

**Escenario:** Asociación exitosa de códigos CUPS a la especialidad

**Endpoint(s):**

- `POST /api/v1/especialidades/11/cups`

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/especialidades/11/cups`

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

_Response body: 201 Created_

![Evidencia](<Captura de pantalla_19-11-2026_141418_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Asociar el código CUPS correspondiente",
  "data": {
    "especialidad_id": 11,
    "total_codigos": 2,
    "codigos_cups": [
      "890281",
      "890381"
    ]
  },
  "success": true
}
```

