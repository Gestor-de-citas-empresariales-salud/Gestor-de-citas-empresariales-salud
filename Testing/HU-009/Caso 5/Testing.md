# HU-009 — CASO 5

**Historia de usuario:** HU-009: Crear especialidades y asociar códigos CUPS

**Escenario:** Códigos CUPS inexistentes o no vigentes

**Endpoint(s):**

- `POST /api/v1/especialidades/11/cups`

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/especialidades/11/cups`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigos_cups": [
    "1223"
  ]
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<Captura de pantalla_19-11-2026_142027_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Uno o más códigos CUPS no existen o no están vigentes",
  "data": null,
  "success": false
}
```

