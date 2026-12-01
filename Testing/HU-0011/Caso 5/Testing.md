# HU-011 — CASO 5

**Historia de usuario:** HU-011: Registrar sedes físicas y crear consultorios

**Escenario:** Sede sin capacidad y tipo de consultorio incompatible

**Endpoint(s):**

- `POST /api/v1/sedes/2/consultorios`
- `POST /api/v1/sedes/3/consultorios`

**Resultado esperado:** 422 Unprocessable Content / 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content / 422 Unprocessable Content ✅ Aprobado

---

## Prueba 1 de 2

_Sede 2._

**Endpoint:** `POST /api/v1/sedes/2/consultorios`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigo": "C-103",
  "tipo": "CONSULTA_EXTERNA"
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<Captura de pantalla_22-11-2026_101844_127.0.0.1.jpeg>)

```json
{
  "mensaje": "La sede no tiene capacidad para alojar un nuevo consultorio",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Sede 3._

**Endpoint:** `POST /api/v1/sedes/3/consultorios`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigo": "C-103",
  "tipo": "CONSULTA_EXTERNA"
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<Captura de pantalla_22-11-2026_101932_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Un consultorio de procedimientos menores no habilita consulta externa general",
  "data": null,
  "success": false
}
```

