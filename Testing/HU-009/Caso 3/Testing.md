# HU-009 — CASO 3

**Historia de usuario:** HU-009: Crear especialidades y asociar códigos CUPS

**Escenario:** Datos inválidos (nombre vacío y código CUPS con tipo incorrecto)

**Endpoint(s):**

- `POST /api/v1/especialidades/`
- `POST /api/v1/especialidades/11/cups`

**Resultado esperado:** 400 Bad Request / 400 Bad Request

**Resultado obtenido:** 400 Bad Request / 400 Bad Request ✅ Aprobado

---

## Prueba 1 de 2

_Nombre de la especialidad vacío._

**Endpoint:** `POST /api/v1/especialidades/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "nombre": "",
  "descripcion": "Atención cardiovascular",
  "alta_complejidad": true
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_19-11-2026_141533_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El campo 'nombre' es obligatorio o muy corto",
  "data": null,
  "success": false
}
```

## Prueba 2 de 2

_Un código CUPS enviado como número en lugar de texto._

**Endpoint:** `POST /api/v1/especialidades/11/cups`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigos_cups": [
    "890281",
    1223
  ]
}
```

_Response body: 400 Bad Request_

![Evidencia](<Captura de pantalla_19-11-2026_14166_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Error en el campo '1': Input should be a valid string",
  "data": null,
  "success": false
}
```

