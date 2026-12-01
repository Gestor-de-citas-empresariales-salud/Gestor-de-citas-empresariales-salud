# HU-011 — CASO 3

**Historia de usuario:** HU-011: Registrar sedes físicas y crear consultorios

**Escenario:** Datos inválidos (nombre numérico y JSON mal formado)

**Endpoint(s):**

- `POST /api/v1/sedes/`

**Resultado esperado:** 400 Bad Request / 400 Bad Request

**Resultado obtenido:** 400 Bad Request / 400 Bad Request ✅ Aprobado

---

## Prueba 1 de 2

_El nombre se envía como número._

**Endpoint:** `POST /api/v1/sedes/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "nombre": 144,
  "direccion": "Cra 33 # 42-10",
  "ciudad": "Bucaramanga",
  "latitud": 7.1193,
  "longitud": -73.1227
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_22-11-2026_101438_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Error en el campo 'nombre': Input should be a valid string",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_JSON mal formado en el campo longitud._

**Endpoint:** `POST /api/v1/sedes/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "nombre": "Sede Cabecera",
  "direccion": "Cra 33 # 42-10",
  "ciudad": "Bucaramanga",
  "latitud": 7.1193,
  "longitud": -"adfgg"
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_22-11-2026_101533_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Error en el campo '126': JSON decode error",
  "data": null,
  "success": false
}
```

