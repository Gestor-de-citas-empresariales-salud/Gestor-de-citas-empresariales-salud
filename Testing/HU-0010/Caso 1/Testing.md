# HU-010 — CASO 1

**Historia de usuario:** HU-010: Parametrizar duración base, requisitos previos y tarifa base de una especialidad

**Escenario:** Definición exitosa de la duración base de la cita

**Endpoint(s):**

- `PUT /api/v1/especialidades/1/duracion-base`

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅ Aprobado

---

## Prueba

**Endpoint:** `PUT /api/v1/especialidades/1/duracion-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "minutos": 40
}
```

_Response body: 200 OK_

![Evidencia](<Captura de pantalla_22-11-2026_8508_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Definir la duración base de la cita por especialidad",
  "data": {
    "especialidad_id": 1,
    "duracion_base_minutos": 40
  },
  "success": true
}
```

