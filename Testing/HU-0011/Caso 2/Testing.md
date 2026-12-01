# HU-011 — CASO 2

**Historia de usuario:** HU-011: Registrar sedes físicas y crear consultorios

**Escenario:** Creación exitosa de un consultorio en una sede

**Endpoint(s):**

- `POST /api/v1/sedes/1/consultorios`

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅ Aprobado

---

## Prueba

**Endpoint:** `POST /api/v1/sedes/1/consultorios`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigo": "C-103",
  "tipo": "CONSULTA_EXTERNA"
}
```

_Response body: 201 Created_

![Evidencia](<Captura de pantalla_22-11-2026_101316_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Crear un consultorio u oficina",
  "data": {
    "consultorio_id": 31,
    "sede_id": 1,
    "codigo": "C-103",
    "tipo": "CONSULTA_EXTERNA"
  },
  "success": true
}
```

