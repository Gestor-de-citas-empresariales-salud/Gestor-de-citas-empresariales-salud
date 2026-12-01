# HU-011 — CASO 4

**Historia de usuario:** HU-011: Registrar sedes físicas y crear consultorios

**Escenario:** Conflicto: ya existe una sede en esa dirección

**Endpoint(s):**

- `POST /api/v1/sedes/`

**Resultado esperado:** 409 Conflict

**Resultado obtenido:** 409 Conflict ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/sedes/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "nombre": "Sede Cabecera",
  "direccion": "Cra 33 # 42-10",
  "ciudad": "Bucaramanga",
  "latitud": 7.1193,
  "longitud": -73.1227
}
```

_Response body: 409 Conflict_

![Evidencia](<Captura de pantalla_22-11-2026_101657_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Ya existe una sede registrada en esa dirección",
  "data": null,
  "success": false
}
```

