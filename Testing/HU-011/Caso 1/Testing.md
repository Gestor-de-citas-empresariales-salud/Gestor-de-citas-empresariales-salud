# HU-011 — CASO 1

**Historia de usuario:** HU-011: Registrar sedes físicas y crear consultorios

**Escenario:** Registro exitoso de una sede física

**Endpoint(s):**

- `POST /api/v1/sedes/`

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅ Aprobado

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

_Response body: 201 Created_

![Evidencia](<Captura de pantalla_22-11-2026_101139_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Registrar una sede física",
  "data": {
    "sede_id": 4,
    "nombre": "Sede Cabecera"
  },
  "success": true
}
```

