# HU-011 — CASO 7

**Historia de usuario:** HU-011: Registrar sedes físicas y crear consultorios

**Escenario:** Falla del servicio al registrar la sede o el consultorio

**Endpoint(s):**

- `POST /api/v1/sedes/`
- `POST /api/v1/sedes/99999999/consultorios`

**Resultado esperado:** 503 Service Unavailable / 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable / 503 Service Unavailable ✅ Aprobado

---

## Prueba 1 de 2

_sede_id = 99999999 (simula falla del servicio)._

**Endpoint:** `POST /api/v1/sedes/99999999/consultorios`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigo": "C-101",
  "tipo": "CONSULTA_EXTERNA"
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_22-11-2026_10818_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar la sede o el consultorio",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_nombre = falla-db (simula falla de base de datos)._

**Endpoint:** `POST /api/v1/sedes/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "nombre": "falla-db",
  "direccion": "Cra 33 # 42-10",
  "ciudad": "Bucaramanga",
  "latitud": 7.1193,
  "longitud": -73.1227
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<Captura de pantalla_22-11-2026_101031_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar la sede o el consultorio",
  "data": null,
  "success": false
}
```

