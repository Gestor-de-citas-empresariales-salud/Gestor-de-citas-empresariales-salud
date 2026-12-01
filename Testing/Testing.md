# GESTOR DE CITAS EMPRESARIALES SALUD

# TESTING: HU-013, HU-014, HU-015, HU-018, HU-019, HU-020, HU-031

---

## 1. DATOS INICIALES PARA EL TESTING

### 1.1. HU-007 Asignar sedes y definir la jornada laboral de un profesional

**ID del profesional de la salud:**

**profesional_id:** 7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22

**Asignar sede:**

```
    {
    "sede_id": 3
    }

```

_Response body:_

```

    {
    "mensaje": "Operación exitosa: Asignar sedes/consultorios al profesional",
    "data": {
        "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
        "sede_id": 3,
        "asignada": true
    },
    "success": true
    }

```

**Asignar jornada laboral:**

```

{
"bloques": [
{
"dia_semana": 1,
"hora_inicio": "07:00",
"hora_fin": "12:00"
},
{
"dia_semana": 1,
"hora_inicio": "14:00",
"hora_fin": "19:00"
}
]
}

```

_Response body:_

```

    {
    "mensaje": "Operación exitosa: Definir una jornada laboral",
    "data": {
        "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
        "horas_semanales": 10,
        "agenda_notificada": true
    },
    "success": true
    }

```

### 1.2. Base de datos en memoria inicial para profesionales

```

profesionales = [
            {
                "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
                "tipo_documento_id": 1,
                "numero_documento": "91234567",
                "nombres": "Andrés",
                "apellidos": "Pérez",
                "tarjeta_profesional": "TP-123456",
                "especialidad_id": 4,
                "email": "andres.perez@clinica.com",
                "estado": "PENDIENTE_VALIDACION",
                "activo": False,
                "estado_rethus": None,
                "codigo_verificacion": None,
            },
            {
                "profesional_id": "a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
                "tipo_documento_id": 1,
                "numero_documento": "1098770654",
                "nombres": "María Fernanda",
                "apellidos": "Rodriguez",
                "tarjeta_profesional": "TP-166671",
                "especialidad_id": 2,
                "email": "mafer@clinica.com",
                "estado": "PENDIENTE_VALIDACION",
                "activo": False,
                "estado_rethus": None,
                "codigo_verificacion": None,
            },
            {
                "profesional_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
                "tipo_documento_id": 1,
                "numero_documento": "1097887563",
                "nombres": "Laura",
                "apellidos": "Pedraza",
                "tarjeta_profesional": "TP-156678",
                "especialidad_id": 4,
                "email": "lalis@clinica.com",
                "estado": "PENDIENTE_VALIDACION",
                "activo": False,
                "estado_rethus": None,
                "codigo_verificacion": None,
            },
        ]

```

---

## 2. TESTING

### 2.1. HU-001: Registrar los datos de un paciente

**Endpoints:**

- `POST /api/v1/pacientes/`

#### CASO 1: Registro exitoso de un paciente adulto

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅

##### Prueba

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098768432",
  "nombres": "Laura",
  "apellidos": "Pedraza Orozco",
  "fecha_nacimiento": "1996-02-8",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 25 # 10-15",
  "password": "********"
}
```

_Response body: 201 Created_

![Evidencia](<HU-001/Caso 1/Captura de pantalla_12-11-2026_162351_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Registrar los datos de un paciente",
  "data": {
    "paciente_id": "52804bbb-ea92-43e0-90b6-a260b3fdc8b2",
    "numero_documento": "1098768432",
    "nombres": "Laura",
    "apellidos": "Pedraza Orozco",
    "token_inicial": "eyJhbGciOi..."
  },
  "success": true
}
```

#### CASO 2: Datos inválidos (correo electrónico sin formato válido)

**Resultado esperado:** 400 Bad Request

**Resultado obtenido:** 400 Bad Request ✅

##### Prueba

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098768435",
  "nombres": "Marcela",
  "apellidos": "Pedraza Orozco",
  "fecha_nacimiento": "1996-02-8",
  "genero_id": 2,
  "email": "Marcecorreo.com",
  "telefono": "3001234567",
  "direccion": "Cra 25 # 10-15",
  "password": "********"
}
```

_Response body: 400 Bad Request_

![Evidencia](<HU-001/Caso 2/Captura de pantalla_12-11-2026_162714_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Los datos o parámetros proporcionados son inválidos o faltan campos requeridos",
  "data": null,
  "success": false
}
```

#### CASO 3: Paciente duplicado (documento ya registrado)

**Resultado esperado:** 409 Conflict

**Resultado obtenido:** 409 Conflict ✅

##### Prueba

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098765432",
  "nombres": "Marcela",
  "apellidos": "Pedraza Orozco",
  "fecha_nacimiento": "1996-02-8",
  "genero_id": 2,
  "email": "Marce@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 25 # 10-15",
  "password": "********"
}
```

_Response body: 409 Conflict_

![Evidencia](<HU-001/Caso 3/Captura de pantalla_12-11-2026_162854_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Ya existe un paciente registrado con el documento indicado",
  "data": null,
  "success": false
}
```

#### CASO 4: Paciente menor de edad: sin tutor y con tutor vinculado

**Resultado esperado:** 422 Unprocessable Content / 201 Created

**Resultado obtenido:** 422 Unprocessable Content / 201 Created ✅

##### Prueba 1 de 2

_Menor de edad sin adulto responsable (tutor_id vacío)._

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098765435",
  "nombres": "Laura",
  "apellidos": "Gómez Ríos",
  "fecha_nacimiento": "2025-04-12",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 27 # 10-15",
  "password": "********",
  "tutor_id": ""
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<HU-001/Caso 4/Captura de pantalla_12-11-2026_165049_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El paciente menor de edad debe estar vinculado a un adulto responsable",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Menor de edad vinculado a un tutor._

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "98765435",
  "nombres": "Lalis",
  "apellidos": "Gómez Ríos",
  "fecha_nacimiento": "2025-04-12",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 27 # 10-15",
  "password": "********",
  "tutor_id": "10987776542"
}
```

_Response body: 201 Created_

![Evidencia](<HU-001/Caso 4/Captura de pantalla_12-11-2026_165125_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Registrar los datos de un paciente",
  "data": {
    "paciente_id": "9be8be86-1a81-45d2-9426-883c9af942d8",
    "numero_documento": "98765435",
    "nombres": "Lalis",
    "apellidos": "Gómez Ríos",
    "token_inicial": "eyJhbGciOi..."
  },
  "success": true
}
```

#### CASO 5: Sin autenticación (401) y sin permisos (403)

**Resultado esperado:** 401 Unauthorized / 403 Forbidden

**Resultado obtenido:** 401 Unauthorized / 403 Forbidden ✅

##### Prueba 1 de 2

_Sin token de autenticación._

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098765466",
  "nombres": "Laura",
  "apellidos": "Gómez Ríos",
  "fecha_nacimiento": "1995-04-12",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 27 # 10-15",
  "password": "********",
  "tutor_id": "1098776542"
}
```

_Response body: 401 Unauthorized_

![Evidencia](<HU-001/Caso 5/Captura de pantalla_12-11-2026_165910_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Token sin permisos._

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "10987654366",
  "nombres": "Laura",
  "apellidos": "Gómez Ríos",
  "fecha_nacimiento": "1995-04-12",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 27 # 10-15",
  "password": "********",
  "tutor_id": "1098776542"
}
```

_Response body: 403 Forbidden_

![Evidencia](<HU-001/Caso 5/Captura de pantalla_12-11-2026_18235_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con los permisos necesarios para realizar esta acción",
  "data": null,
  "success": false
}
```

#### CASO 6: Falla del servicio al registrar el paciente

**Resultado esperado:** 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable ✅

##### Prueba

**Endpoint:** `POST /api/v1/pacientes/`

**Autenticación:** `Authorization: Bearer swd4`

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "9999999999",
  "nombres": "Jimena",
  "apellidos": "Gómez Ríos",
  "fecha_nacimiento": "1995-04-12",
  "genero_id": 2,
  "email": "laura@correo.com",
  "telefono": "3001234567",
  "direccion": "Cra 27 # 10-15",
  "password": "********",
  "tutor_id": "1098776542"
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<HU-001/Caso 6/Captura de pantalla_12-11-2026_17524_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar el paciente",
  "data": null,
  "success": false
}
```

### 3.2. HU-002: Modificar los datos de contacto de un paciente

**Endpoints:**

- `PATCH /api/v1/pacientes/{paciente_id}/contacto`

#### CASO 1: Actualización exitosa de los datos de contacto

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅

##### Prueba

**Endpoint:** `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Autenticación:** `Authorization: Bearer dedfeefe`

_Request body:_

```json
{
  "email": "lalis@correo.com",
  "telefono": "3003312213",
  "direccion": "string"
}
```

_Response body: 200 OK_

![Evidencia](<HU-002/Caso 1/Captura de pantalla_14-11-2026_8113_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Modificar un contacto",
  "data": {
    "paciente_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
    "email": "lalis@correo.com",
    "telefono": "3003312213",
    "direccion": "Cra 27 # 10-15",
    "fecha_actualizacion": "2026-11-14T08:10:12.538709"
  },
  "success": true
}
```

#### CASO 2: Datos inválidos (correo electrónico sin formato válido)

**Resultado esperado:** 400 Bad Request

**Resultado obtenido:** 400 Bad Request ✅

##### Prueba

**Endpoint:** `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Autenticación:** `Authorization: Bearer dedfeefe`

_Request body:_

```json
{
  "email": "laliscorreo.com",
  "telefono": "3003312213",
  "direccion": "string"
}
```

_Response body: 400 Bad Request_

![Evidencia](<HU-002/Caso 2/Captura de pantalla_14-11-2026_81442_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Los datos o parámetros proporcionados son inválidos o faltan campos requeridos",
  "data": null,
  "success": false
}
```

#### CASO 3: Paciente no encontrado

**Resultado esperado:** 404 Not Found

**Resultado obtenido:** 404 Not Found ✅

##### Prueba

_paciente_id = 1 (no existe)._

**Endpoint:** `PATCH /api/v1/pacientes/1/contacto`

**Autenticación:** `Authorization: Bearer dedfeefe`

_Request body:_

```json
{
  "email": "marta@orreo.com",
  "telefono": "3098765432",
  "direccion": "Cll 54 86-23"
}
```

_Response body: 404 Not Found_

![Evidencia](<HU-002/Caso 3/Captura de pantalla_14-11-2026_81714_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No se encontró el paciente indicado",
  "data": null,
  "success": false
}
```

#### CASO 4: Conflicto: el paciente ya tiene una dirección primaria de residencia

**Resultado esperado:** 409 Conflict

**Resultado obtenido:** 409 Conflict ✅

##### Prueba

**Endpoint:** `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Autenticación:** `Authorization: Bearer dedfeefe`

_Request body:_

```json
{
  "email": "user@example.com",
  "telefono": "string",
  "direccion": "Cra 27 # 10-15"
}
```

_Response body: 409 Conflict_

![Evidencia](<HU-002/Caso 4/Captura de pantalla_14-11-2026_82026_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El paciente ya tiene una dirección primaria de residencia registrada",
  "data": null,
  "success": false
}
```

#### CASO 5: Sin autenticación (401) y sin permisos (403)

**Resultado esperado:** 401 Unauthorized / 403 Forbidden

**Resultado obtenido:** 401 Unauthorized / 403 Forbidden ✅

##### Prueba 1 de 2

_Sin token de autenticación._

**Endpoint:** `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "email": "user@example.com",
  "telefono": "3153045672",
  "direccion": "string"
}
```

_Response body: 401 Unauthorized_

![Evidencia](<HU-002/Caso 5/Captura de pantalla_14-11-2026_82230_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Token sin permisos._

**Endpoint:** `PATCH /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contacto`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "email": "user@example.com",
  "telefono": "3153045672",
  "direccion": "string"
}
```

_Response body: 403 Forbidden_

![Evidencia](<HU-002/Caso 5/Captura de pantalla_14-11-2026_82312_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

#### CASO 6: Falla del servicio al actualizar los datos de contacto

**Resultado esperado:** 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable ✅

##### Prueba

_paciente_id = falla-db (simula falla de base de datos)._

**Endpoint:** `PATCH /api/v1/pacientes/falla-db/contacto`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "email": "user@example.com",
  "telefono": "3153045672",
  "direccion": "string"
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<HU-002/Caso 6/Captura de pantalla_14-11-2026_82633_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible actualizar los datos de contacto",
  "data": null,
  "success": false
}
```

### 2.3. HU-005: Gestionar los contactos de emergencia del paciente

**Endpoints:**

- `PUT /api/v1/pacientes/{paciente_id}/contactos-emergencia`

#### CASO 1: Registro exitoso de un contacto de emergencia

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅

##### Prueba

**Endpoint:** `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "contactos": [
    {
      "nombre": "Marge",
      "parentesco": "Madre",
      "telefono": "3012366234"
    }
  ]
}
```

_Response body: 200 OK_

![Evidencia](<HU-005/Caso 1/Captura de pantalla_15-11-2026_124119_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Gestionar los contactos de emergencia del paciente",
  "data": {
    "paciente_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
    "total_contactos": 1,
    "contactos": [
      {
        "contacto_id": 501,
        "nombre": "Marge",
        "parentesco": "Madre",
        "telefono": "3012366234"
      }
    ]
  },
  "success": true
}
```

#### CASO 2: Datos inválidos (nombre del contacto vacío)

**Resultado esperado:** 400 Bad Request

**Resultado obtenido:** 400 Bad Request ✅

##### Prueba

**Endpoint:** `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "contactos": [
    {
      "nombre": "",
      "parentesco": "Madre",
      "telefono": "3012366234"
    }
  ]
}
```

_Response body: 400 Bad Request_

![Evidencia](<HU-005/Caso 2/Captura de pantalla_15-11-2026_124223_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El campo 'nombre' es obligatorio o muy corto",
  "data": null,
  "success": false
}
```

#### CASO 3: Se supera el número máximo de contactos permitidos

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅

##### Prueba

_Se envían 3 contactos._

**Endpoint:** `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "contactos": [
    {
      "nombre": "Marge",
      "parentesco": "Madre",
      "telefono": "3012366234"
    },
    {
      "nombre": "Homer",
      "parentesco": "Padre",
      "telefono": "3002366234"
    },
    {
      "nombre": "Bart",
      "parentesco": "Hermano",
      "telefono": "3022366234"
    }
  ]
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<HU-005/Caso 3/Captura de pantalla_15-11-2026_124425_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Se superó el número máximo de contactos de emergencia permitidos",
  "data": null,
  "success": false
}
```

#### CASO 4: Teléfono del contacto con formato inválido

**Resultado esperado:** 400 Bad Request

**Resultado obtenido:** 400 Bad Request ✅

##### Prueba

**Endpoint:** `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "contactos": [
    {
      "nombre": "Marge",
      "parentesco": "Madre",
      "telefono": "mnh"
    }
  ]
}
```

_Response body: 400 Bad Request_

![Evidencia](<HU-005/Caso 4/Captura de pantalla_15-11-2026_124529_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El teléfono del contacto no tiene un formato válido",
  "data": null,
  "success": false
}
```

#### CASO 5: Sin autenticación (token inválido o ausente)

**Resultado esperado:** 401 Unauthorized / 401 Unauthorized

**Resultado obtenido:** 401 Unauthorized / 401 Unauthorized ✅

##### Prueba 1 de 2

_Sin token de autenticación (primera ejecución)._

**Endpoint:** `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "contactos": [
    {
      "nombre": "Marge",
      "parentesco": "Madre",
      "telefono": "3012366234"
    }
  ]
}
```

_Response body: 401 Unauthorized_

![Evidencia](<HU-005/Caso 5/Captura de pantalla_15-11-2026_124618_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Sin token de autenticación (segunda ejecución)._

**Endpoint:** `PUT /api/v1/pacientes/b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10/contactos-emergencia`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "contactos": [
    {
      "nombre": "Marge",
      "parentesco": "Madre",
      "telefono": "3012366234"
    }
  ]
}
```

_Response body: 401 Unauthorized_

![Evidencia](<HU-005/Caso 5/Captura de pantalla_15-11-2026_124657_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

#### CASO 6: Falla del servicio al registrar los contactos

**Resultado esperado:** 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable ✅

##### Prueba

_paciente_id = falla-db (simula falla de base de datos)._

**Endpoint:** `PUT /api/v1/pacientes/falla-db/contactos-emergencia`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "contactos": [
    {
      "nombre": "Marge",
      "parentesco": "Madre",
      "telefono": "3012366234"
    }
  ]
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<HU-005/Caso 6/Captura de pantalla_15-11-2026_124756_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar los contactos de emergencia",
  "data": null,
  "success": false
}
```

### 2.4. HU-006: Crear el perfil de un profesional de la salud y validar su licencia (RETHUS)

**Endpoints:**

- `POST /api/v1/profesionales/`
- `POST /api/v1/profesionales/{profesional_id}/validacion-rethus`

#### CASO 1: Creación exitosa del perfil del profesional

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅

##### Prueba

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "1098776652",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-123856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 201 Created_

![Evidencia](<HU-006/Caso 1/Captura de pantalla_15-11-2026_144414_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Crear un perfil de un profesional de la salud",
  "data": {
    "profesional_id": "2bae0a8e-c92a-4bd4-854c-6f59405670c6",
    "usuario_creado": true,
    "estado": "PENDIENTE_VALIDACION"
  },
  "success": true
}
```

#### CASO 2: Validación RETHUS exitosa (profesional habilitado)

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅

##### Prueba

**Endpoint:** `POST /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/validacion-rethus`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "numero_documento": "91234567",
  "tarjeta_profesional": "TP-123456"
}
```

_Response body: 200 OK_

![Evidencia](<HU-006/Caso 2/Captura de pantalla_15-11-2026_144942_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Validar la licencia médica del profesional (RETHUS)",
  "data": {
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "estado_rethus": "HABILITADO",
    "codigo_verificacion": "RTH-889900",
    "activo": true
  },
  "success": true
}
```

#### CASO 3: Datos inválidos (número de documento vacío)

**Resultado esperado:** 400 Bad Request

**Resultado obtenido:** 400 Bad Request ✅

##### Prueba

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "tipo_documento_id": 1,
  "numero_documento": "",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-123856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 400 Bad Request_

![Evidencia](<HU-006/Caso 3/Captura de pantalla_15-11-2026_14516_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El campo 'numero_documento' es obligatorio o muy corto",
  "data": null,
  "success": false
}
```

#### CASO 4: Profesional no habilitado en RETHUS

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅

##### Prueba

**Endpoint:** `POST /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/validacion-rethus`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "numero_documento": "91234567",
  "tarjeta_profesional": "TP-INHABILITADA"
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<HU-006/Caso 4/Captura de pantalla_15-11-2026_145711_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El profesional no se encuentra habilitado en RETHUS",
  "data": null,
  "success": false
}
```

#### CASO 5: Conflicto: tarjeta profesional ya registrada

**Resultado esperado:** 409 Conflict

**Resultado obtenido:** 409 Conflict ✅

##### Prueba

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "tipo_documento_id": 8,
  "numero_documento": "1098776651",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-223856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 409 Conflict_

![Evidencia](<HU-006/Caso 5/Captura de pantalla_15-11-2026_145331_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Ya existe un profesional con esa tarjeta profesional",
  "data": null,
  "success": false
}
```

#### CASO 6: Sin autenticación (401) y sin permisos (403)

**Resultado esperado:** 401 Unauthorized / 403 Forbidden

**Resultado obtenido:** 401 Unauthorized / 403 Forbidden ✅

##### Prueba 1 de 2

_Sin token de autenticación._

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "tipo_documento_id": 8,
  "numero_documento": "10987766521",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-523856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 401 Unauthorized_

![Evidencia](<HU-006/Caso 6/Captura de pantalla_15-11-2026_145822_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Token sin permisos._

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "tipo_documento_id": 8,
  "numero_documento": "10987766521",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-523856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 403 Forbidden_

![Evidencia](<HU-006/Caso 6/Captura de pantalla_15-11-2026_145929_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

#### CASO 7: Falla del servicio al registrar el profesional y al consultar RETHUS

**Resultado esperado:** 503 Service Unavailable / 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable / 503 Service Unavailable ✅

##### Prueba 1 de 2

_Falla al registrar el profesional._

**Endpoint:** `POST /api/v1/profesionales/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "tipo_documento_id": 8,
  "numero_documento": "99999999",
  "nombres": "Carlos",
  "apellidos": "Jaimes",
  "tarjeta_profesional": "TP-523856",
  "especialidad_id": 4,
  "email": "carlos.jaimes@clinica.com"
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<HU-006/Caso 7/Captura de pantalla_15-11-2026_1521_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar el profesional",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_profesional_id = falla-externa (simula falla del servicio RETHUS)._

**Endpoint:** `POST /api/v1/profesionales/falla-externa/validacion-rethus`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "numero_documento": "169877654",
  "tarjeta_profesional": "TP-45666"
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<HU-006/Caso 7/Captura de pantalla_15-11-2026_15330_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible consultar el servicio RETHUS",
  "data": null,
  "success": false
}
```

### 2.5. HU-007: Asignar sedes y definir la jornada laboral de un profesional

**Endpoints:**

- `POST /api/v1/profesionales/{profesional_id}/sedes`
- `PUT /api/v1/profesionales/{profesional_id}/jornada-laboral`

#### CASO 1: Asignación exitosa de una sede al profesional

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅

##### Prueba

**Endpoint:** `POST /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/sedes`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "sede_id": 3
}
```

_Response body: 201 Created_

![Evidencia](<HU-007/Caso 1/Captura de pantalla_19-11-2026_114853_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Asignar sedes/consultorios al profesional",
  "data": {
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "sede_id": 3,
    "asignada": true
  },
  "success": true
}
```

#### CASO 2: Definición exitosa de la jornada laboral

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅

##### Prueba

**Endpoint:** `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "bloques": [
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "12:00"
    }
  ]
}
```

_Response body: 200 OK_

![Evidencia](<HU-007/Caso 2/Captura de pantalla_19-11-2026_115937_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Definir una jornada laboral",
  "data": {
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "horas_semanales": 5,
    "agenda_notificada": true
  },
  "success": true
}
```

#### CASO 3: Formato de hora inválido

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅

##### Prueba

**Endpoint:** `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "bloques": [
    {
      "dia_semana": 1,
      "hora_inicio": "fsgrh",
      "hora_fin": "12:00"
    }
  ]
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<HU-007/Caso 3/Captura de pantalla_19-11-2026_115847_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Formato de hora inválido, use HH:MM",
  "data": null,
  "success": false
}
```

#### CASO 4: Turno que supera las 12 horas continuas permitidas

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅

##### Prueba

**Endpoint:** `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "bloques": [
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "22:00"
    }
  ]
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<HU-007/Caso 4/Captura de pantalla_19-11-2026_12010_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El turno supera las 12 horas continuas permitidas",
  "data": null,
  "success": false
}
```

#### CASO 5: Profesional que supera el máximo de 160 horas mensuales

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅

##### Prueba

_Se envían varios bloques repetidos (dia_semana 1, 7:00 a 17:00)._

**Endpoint:** `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "bloques": [
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    }
  ]
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<HU-007/Caso 5/Captura de pantalla_19-11-2026_12052_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El profesional supera el máximo de 160 horas mensuales",
  "data": null,
  "success": false
}
```

#### CASO 6: Sin permisos (403) y sin autenticación (401)

**Resultado esperado:** 403 Forbidden / 401 Unauthorized

**Resultado obtenido:** 403 Forbidden / 401 Unauthorized ✅

##### Prueba 1 de 2

_Mismo body del Caso 5._

**Endpoint:** `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Autenticación:** (no visible en la captura)

_Request body:_

```json
{
  "bloques": [
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    }
  ]
}
```

_Response body: 403 Forbidden_

![Evidencia](<HU-007/Caso 6/Captura de pantalla_19-11-2026_12511_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Mismo body del Caso 5._

**Endpoint:** `PUT /api/v1/profesionales/7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22/jornada-laboral`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "bloques": [
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    },
    {
      "dia_semana": 1,
      "hora_inicio": "7:00",
      "hora_fin": "17:00"
    }
  ]
}
```

_Response body: 401 Unauthorized_

![Evidencia](<HU-007/Caso 6/Captura de pantalla_19-11-2026_12532_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

#### CASO 7: Falla del servicio al registrar la asignación o la jornada

**Resultado esperado:** 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable ✅

##### Prueba

_profesional_id = falla-db (simula falla de base de datos)._

**Endpoint:** `PUT /api/v1/profesionales/falla-db/jornada-laboral`

**Autenticación:** (no visible en la captura)

_Request body:_

```json
(ver captura)
```

_Response body: 503 Service Unavailable_

![Evidencia](<HU-007/Caso 7/Captura de pantalla_19-11-2026_12632_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar la asignación o la jornada del profesional",
  "data": null,
  "success": false
}
```

### 2.6. HU-009: Crear especialidades y asociar códigos CUPS

**Endpoints:**

- `POST /api/v1/especialidades/`
- `POST /api/v1/especialidades/{especialidad_id}/cups`

#### CASO 1: Creación exitosa de una especialidad

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅

##### Prueba

**Endpoint:** `POST /api/v1/especialidades/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "nombre": "Cardiología",
  "descripcion": "Atención cardiovascular",
  "alta_complejidad": true
}
```

_Response body: 201 Created_

![Evidencia](<HU-009/Caso 1/Captura de pantalla_19-11-2026_141145_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Crear una nueva especialidad",
  "data": {
    "especialidad_id": 11,
    "nombre": "Cardiología"
  },
  "success": true
}
```

#### CASO 2: Asociación exitosa de códigos CUPS a la especialidad

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅

##### Prueba

**Endpoint:** `POST /api/v1/especialidades/11/cups`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigos_cups": ["890281", "890381"]
}
```

_Response body: 201 Created_

![Evidencia](<HU-009/Caso 2/Captura de pantalla_19-11-2026_141418_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Asociar el código CUPS correspondiente",
  "data": {
    "especialidad_id": 11,
    "total_codigos": 2,
    "codigos_cups": ["890281", "890381"]
  },
  "success": true
}
```

#### CASO 3: Datos inválidos (nombre vacío y código CUPS con tipo incorrecto)

**Resultado esperado:** 400 Bad Request / 400 Bad Request

**Resultado obtenido:** 400 Bad Request / 400 Bad Request ✅

##### Prueba 1 de 2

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

![Evidencia](<HU-009/Caso 3/Captura de pantalla_19-11-2026_141533_127.0.0.1.jpeg>)

```json
{
  "mensaje": "El campo 'nombre' es obligatorio o muy corto",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Un código CUPS enviado como número en lugar de texto._

**Endpoint:** `POST /api/v1/especialidades/11/cups`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigos_cups": ["890281", 1223]
}
```

_Response body: 400 Bad Request_

![Evidencia](<HU-009/Caso 3/Captura de pantalla_19-11-2026_14166_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Error en el campo '1': Input should be a valid string",
  "data": null,
  "success": false
}
```

#### CASO 4: Conflicto: especialidad con nombre ya existente

**Resultado esperado:** 409 Conflict

**Resultado obtenido:** 409 Conflict ✅

##### Prueba

**Endpoint:** `POST /api/v1/especialidades/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "nombre": "Cardiología",
  "descripcion": "Atención cardiovascular",
  "alta_complejidad": true
}
```

_Response body: 409 Conflict_

![Evidencia](<HU-009/Caso 4/Captura de pantalla_19-11-2026_141721_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Ya existe una especialidad con ese nombre",
  "data": null,
  "success": false
}
```

#### CASO 5: Códigos CUPS inexistentes o no vigentes

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅

##### Prueba

**Endpoint:** `POST /api/v1/especialidades/11/cups`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigos_cups": ["1223"]
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<HU-009/Caso 5/Captura de pantalla_19-11-2026_142027_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Uno o más códigos CUPS no existen o no están vigentes",
  "data": null,
  "success": false
}
```

#### CASO 6: Sin permisos (403) y sin autenticación (401)

**Resultado esperado:** 403 Forbidden / 401 Unauthorized

**Resultado obtenido:** 403 Forbidden / 401 Unauthorized ✅

##### Prueba 1 de 2

_Token sin permisos._

**Endpoint:** `POST /api/v1/especialidades/11/cups`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "codigos_cups": ["890281", "890381"]
}
```

_Response body: 403 Forbidden_

![Evidencia](<HU-009/Caso 6/Captura de pantalla_19-11-2026_142126_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Sin token de autenticación._

**Endpoint:** `POST /api/v1/especialidades/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "nombre": "Trauma",
  "descripcion": "Atención general",
  "alta_complejidad": true
}
```

_Response body: 401 Unauthorized_

![Evidencia](<HU-009/Caso 6/Captura de pantalla_19-11-2026_14228_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

#### CASO 7: Falla del servicio al asociar CUPS y al crear la especialidad

**Resultado esperado:** 503 Service Unavailable / 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable / 503 Service Unavailable ✅

##### Prueba 1 de 2

_especialidad_id = 99999999 (simula falla del servicio)._

**Endpoint:** `POST /api/v1/especialidades/99999999/cups`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "codigos_cups": ["890281", "890381"]
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<HU-009/Caso 7/Captura de pantalla_19-11-2026_143736_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar la especialidad",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Falla al registrar la especialidad._

**Endpoint:** `POST /api/v1/especialidades/`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "nombre": "(ver captura)",
  "descripcion": "Atención cardiovascular",
  "alta_complejidad": true
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<HU-009/Caso 7/Captura de pantalla_19-11-2026_144259_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar la especialidad",
  "data": null,
  "success": false
}
```

### 2.7. HU-010: Parametrizar duración base, requisitos previos y tarifa base de una especialidad

**Endpoints:**

- `PUT /api/v1/especialidades/{especialidad_id}/duracion-base`
- `PUT /api/v1/especialidades/{especialidad_id}/requisitos-previos`
- `PUT /api/v1/especialidades/{especialidad_id}/tarifa-base`

#### CASO 1: Definición exitosa de la duración base de la cita

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅

##### Prueba

**Endpoint:** `PUT /api/v1/especialidades/1/duracion-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "minutos": 40
}
```

_Response body: 200 OK_

![Evidencia](<HU-0010/Caso 1/Captura de pantalla_22-11-2026_8508_127.0.0.1.jpeg>)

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

#### CASO 2: Parametrización exitosa de requisitos previos

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅

##### Prueba

**Endpoint:** `PUT /api/v1/especialidades/1/requisitos-previos`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "texto": "Asistir con 8 horas de ayuno y traer exámenes previos."
}
```

_Response body: 200 OK_

![Evidencia](<HU-0010/Caso 2/Captura de pantalla_22-11-2026_85145_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Parametrizar requisitos previos o preparación",
  "data": {
    "especialidad_id": 1,
    "requisitos_registrados": true
  },
  "success": true
}
```

#### CASO 3: Establecimiento exitoso de la tarifa base

**Resultado esperado:** 200 OK

**Resultado obtenido:** 200 OK ✅

##### Prueba

**Endpoint:** `PUT /api/v1/especialidades/1/tarifa-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "valor": 35000,
  "moneda": "COP"
}
```

_Response body: 200 OK_

![Evidencia](<HU-0010/Caso 3/Captura de pantalla_22-11-2026_85320_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Operación exitosa: Establecer una tarifa base para el copago",
  "data": {
    "especialidad_id": 1,
    "tarifa_base": 35000,
    "moneda": "COP"
  },
  "success": true
}
```

#### CASO 4: Datos inválidos en la duración base (JSON mal formado y valor no numérico)

**Resultado esperado:** 400 Bad Request / 400 Bad Request

**Resultado obtenido:** 400 Bad Request / 400 Bad Request ✅

##### Prueba 1 de 2

_JSON mal formado: el campo minutos queda sin valor._

**Endpoint:** `PUT /api/v1/especialidades/1/duracion-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "minutos":
}
```

_Response body: 400 Bad Request_

![Evidencia](<HU-0010/Caso 4/Captura de pantalla_22-11-2026_85459_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Error en el campo '16': JSON decode error",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Valor de texto en un campo entero._

**Endpoint:** `PUT /api/v1/especialidades/1/duracion-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "minutos": "mnhg"
}
```

_Response body: 400 Bad Request_

![Evidencia](<HU-0010/Caso 4/Captura de pantalla_22-11-2026_85522_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Error en el campo 'minutos': Input should be a valid integer, unable to parse string as an integer",
  "data": null,
  "success": false
}
```

#### CASO 5: Duración inferior al mínimo para consultas de primera vez de alta complejidad

**Resultado esperado:** 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content ✅

##### Prueba

**Endpoint:** `PUT /api/v1/especialidades/4/duracion-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "minutos": 10
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<HU-0010/Caso 5/Captura de pantalla_22-11-2026_85714_127.0.0.1.jpeg>)

```json
{
  "mensaje": "La duración mínima para consultas de primera vez de alta complejidad es 40 minutos",
  "data": null,
  "success": false
}
```

#### CASO 6: Tarifa base inválida (cero y negativa)

**Resultado esperado:** 422 Unprocessable Content / 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content / 422 Unprocessable Content ✅

##### Prueba 1 de 2

_Valor igual a cero._

**Endpoint:** `PUT /api/v1/especialidades/1/tarifa-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "valor": 0,
  "moneda": "COP"
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<HU-0010/Caso 6/Captura de pantalla_22-11-2026_85821_127.0.0.1.jpeg>)

```json
{
  "mensaje": "La tarifa base debe ser mayor a cero",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Valor negativo._

**Endpoint:** `PUT /api/v1/especialidades/1/tarifa-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "valor": -98000,
  "moneda": "COP"
}
```

_Response body: 422 Unprocessable Content_

![Evidencia](<HU-0010/Caso 6/Captura de pantalla_22-11-2026_85843_127.0.0.1.jpeg>)

```json
{
  "mensaje": "La tarifa base debe ser mayor a cero",
  "data": null,
  "success": false
}
```

#### CASO 7: Sin autenticación (401) y sin permisos (403)

**Resultado esperado:** 401 Unauthorized / 403 Forbidden

**Resultado obtenido:** 401 Unauthorized / 403 Forbidden ✅

##### Prueba 1 de 2

_Sin token de autenticación._

**Endpoint:** `PUT /api/v1/especialidades/1/duracion-base`

**Autenticación:** Sin encabezado `Authorization` (sin token)

_Request body:_

```json
{
  "minutos": 40
}
```

_Response body: 401 Unauthorized_

![Evidencia](<HU-0010/Caso 7/Captura de pantalla_22-11-2026_84619_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Token sin permisos._

**Endpoint:** `PUT /api/v1/especialidades/1/duracion-base`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

_Request body:_

```json
{
  "minutos": 40
}
```

_Response body: 403 Forbidden_

![Evidencia](<HU-0010/Caso 7/Captura de pantalla_22-11-2026_84642_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

#### CASO 8: Falla del servicio al actualizar los parámetros de la especialidad

**Resultado esperado:** 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable ✅

##### Prueba

_especialidad_id = 99999999 (simula falla del servicio)._

**Endpoint:** `PUT /api/v1/especialidades/99999999/duracion-base`

**Autenticación:** `Authorization: Bearer token_admin`

_Request body:_

```json
{
  "minutos": 40
}
```

_Response body: 503 Service Unavailable_

![Evidencia](<HU-0010/Caso 8/Captura de pantalla_22-11-2026_84914_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible actualizar los parámetros de la especialidad",
  "data": null,
  "success": false
}
```

### 2.8. HU-011: Registrar sedes físicas y crear consultorios

**Endpoints:**

- `POST /api/v1/sedes/`
- `POST /api/v1/sedes/{sede_id}/consultorios`

#### CASO 1: Registro exitoso de una sede física

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅

##### Prueba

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

![Evidencia](<HU-0011/Caso 1/Captura de pantalla_22-11-2026_101139_127.0.0.1.jpeg>)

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

#### CASO 2: Creación exitosa de un consultorio en una sede

**Resultado esperado:** 201 Created

**Resultado obtenido:** 201 Created ✅

##### Prueba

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

![Evidencia](<HU-0011/Caso 2/Captura de pantalla_22-11-2026_101316_127.0.0.1.jpeg>)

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

#### CASO 3: Datos inválidos (nombre numérico y JSON mal formado)

**Resultado esperado:** 400 Bad Request / 400 Bad Request

**Resultado obtenido:** 400 Bad Request / 400 Bad Request ✅

##### Prueba 1 de 2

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

![Evidencia](<HU-0011/Caso 3/Captura de pantalla_22-11-2026_101438_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Error en el campo 'nombre': Input should be a valid string",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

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

![Evidencia](<HU-0011/Caso 3/Captura de pantalla_22-11-2026_101533_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Error en el campo '126': JSON decode error",
  "data": null,
  "success": false
}
```

#### CASO 4: Conflicto: ya existe una sede en esa dirección

**Resultado esperado:** 409 Conflict

**Resultado obtenido:** 409 Conflict ✅

##### Prueba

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

![Evidencia](<HU-0011/Caso 4/Captura de pantalla_22-11-2026_101657_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Ya existe una sede registrada en esa dirección",
  "data": null,
  "success": false
}
```

#### CASO 5: Sede sin capacidad y tipo de consultorio incompatible

**Resultado esperado:** 422 Unprocessable Content / 422 Unprocessable Content

**Resultado obtenido:** 422 Unprocessable Content / 422 Unprocessable Content ✅

##### Prueba 1 de 2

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

![Evidencia](<HU-0011/Caso 5/Captura de pantalla_22-11-2026_101844_127.0.0.1.jpeg>)

```json
{
  "mensaje": "La sede no tiene capacidad para alojar un nuevo consultorio",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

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

![Evidencia](<HU-0011/Caso 5/Captura de pantalla_22-11-2026_101932_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Un consultorio de procedimientos menores no habilita consulta externa general",
  "data": null,
  "success": false
}
```

#### CASO 6: Sin autenticación (401) y sin permisos (403)

**Resultado esperado:** 401 Unauthorized / 403 Forbidden

**Resultado obtenido:** 401 Unauthorized / 403 Forbidden ✅

##### Prueba 1 de 2

_Sin token de autenticación._

**Endpoint:** `POST /api/v1/sedes/`

**Autenticación:** Sin encabezado `Authorization` (sin token)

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

_Response body: 401 Unauthorized_

![Evidencia](<HU-0011/Caso 6/Captura de pantalla_22-11-2026_1015_127.0.0.1.jpeg>)

```json
{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

_Token sin permisos._

**Endpoint:** `POST /api/v1/sedes/`

**Autenticación:** `Authorization: Bearer token_sin_permiso`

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

_Response body: 403 Forbidden_

![Evidencia](<HU-0011/Caso 6/Captura de pantalla_22-11-2026_10146_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}
```

#### CASO 7: Falla del servicio al registrar la sede o el consultorio

**Resultado esperado:** 503 Service Unavailable / 503 Service Unavailable

**Resultado obtenido:** 503 Service Unavailable / 503 Service Unavailable ✅

##### Prueba 1 de 2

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

![Evidencia](<HU-0011/Caso 7/Captura de pantalla_22-11-2026_10818_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar la sede o el consultorio",
  "data": null,
  "success": false
}
```

##### Prueba 2 de 2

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

![Evidencia](<HU-0011/Caso 7/Captura de pantalla_22-11-2026_101031_127.0.0.1.jpeg>)

```json
{
  "mensaje": "No fue posible registrar la sede o el consultorio",
  "data": null,
  "success": false
}
```

### 2.9. HU-013: Controlar el límite de aforo de una sede

**CASO 1:**

_Request body:_

**sede_id:** 1

**Máxima capacidad por hora:**

```

{
    "max_capacity_hora": 3
}

```

_Response body: 200_

![Evidencia Caso 1](<HU-013/Caso 1/Captura de pantalla_25-11-2026_11372_127.0.0.1.jpeg>)

```

{
  "mensaje": "Operación exitosa: Controlar el límite de aforo por sede",
  "data": {
    "sede_id": 1,
    "max_capacity_hora": 3
  },
  "success": true
}

```

**CASO 2:**

_Request body:_

**sede_id:** 1

**Máxima capacidad por hora:**

```

{
    "max_capacity_hora": "jjk"
}

```

_Response body: 400 Error: Bad request_

![Evidencia Caso 2](<HU-013/Caso 2/Captura de pantalla_25-11-2026_11425_127.0.0.1.jpeg>)

```

{
  "mensaje": "El aforo debe ser un número entero positivo",
  "data": null,
  "success": false
}

```

**CASO 3:**

_Request body:_

**sede_id:** 2

**Máxima capacidad por hora:**

```

{
    "max_capacity_hora": 9
}

```

_Response body: 422 Error: Unprocessable content_

![Evidencia Caso 3](<HU-013/Caso 3/Captura de pantalla_25-11-2026_114757_127.0.0.1.jpeg>)

```

{
  "mensaje": "El aforo supera la capacidad de los consultorios activos de la sede",
  "data": null,
  "success": false
}

```

**CASO 4:**

_Request body:_

**sede_id:** 3

**Máxima capacidad por hora:**

```

{
    "max_capacity_hora": 0
}

```

_Response body: 400 Error: Bad request_

![Evidencia Caso 4](<HU-013/Caso 4/Captura de pantalla_25-11-2026_11495_127.0.0.1.jpeg>)

![Evidencia Caso 4](<HU-013/Caso 4/Captura de pantalla_25-11-2026_114838_127.0.0.1.jpeg>)

![Evidencia Caso 4](<HU-013/Caso 4/Captura de pantalla_25-11-2026_114922_127.0.0.1.jpeg>)

```

{
  "mensaje": "El aforo debe ser un número entero positivo",
  "data": null,
  "success": false
}

```

**CASO 5:**

_Request body:_

**sede_id:** 1

**Máxima capacidad por hora:**

```

{
    "max_capacity_hora": 1
}

```

_Response body: 401 Error: Unathorized or 403 Error: Frobidden_

![Evidencia Caso 5](<HU-013/Caso 5/Captura de pantalla_25-11-2026_115145_127.0.0.1.jpeg>)

![Evidencia Caso 5](<HU-013/Caso 5/Captura de pantalla_25-11-2026_115215_127.0.0.1.jpeg>)

```

{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}

```

```

{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}

```

**CASO 6:**

_Request body:_

**sede_id:** 99999999

**Máxima capacidad por hora:**

```

{
    "max_capacity_hora": 3
}

```

_Response body: 503 Error: Service unavailable_

![Evidencia Caso 6](<HU-013/Caso 6/Captura de pantalla_25-11-2026_11536_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible actualizar el aforo de la sede",
  "data": null,
  "success": false
}

```

### 2.11. HU-014: Generar los espacios de la agenda médica

**CASO 1:**

_Request body:_

```

{
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "sede_id": 3,
    "especialidad_id": 4,
    "fecha_inicio": "2026-11-15",
    "fecha_fin": "2026-11-30"
}

```

_Response body: 201_

![Evidencia Caso 1](<HU-014/Caso 1/Captura de pantalla_25-11-2026_12818_127.0.0.1.jpeg>)

```

{
  "mensaje": "Operación exitosa: Crear espacios en la agenda",
  "data": {
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "total_espacios_generados": 75
  },
  "success": true
}

```

**CASO 2:**

_Request body:_

```

{
    "profesional_id":
    "sede_id": "jd",
    "especialidad_id": 4,
    "fecha_inicio": "2026-11-15",
    "fecha_fin": "2026-11-30"
}

```

```

{
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "sede_id": "jd",
    "especialidad_id": 4,
    "fecha_inicio": "2026-11-15",
    "fecha_fin": "2026-11-30"
}

```

_Response body: 400 Error: Bad request_

![Evidencia Caso 2](<HU-014/Caso 2/Captura de pantalla_25-11-2026_12916_127.0.0.1.jpeg>)

![Evidencia Caso 2](<HU-014/Caso 2/Captura de pantalla_25-11-2026_12959_127.0.0.1.jpeg>)

```

{
  "mensaje": "Error en el campo '34': JSON decode error",
  "data": null,
  "success": false
}

```

```

{
  "mensaje": "Error en el campo 'sede_id': Input should be a valid integer, unable to parse string as an integer",
  "data": null,
  "success": false
}

```

**CASO 3:**

_Request body:_

```

{
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "sede_id": 3,
    "especialidad_id": 4,
    "fecha_inicio": "2026-11-15",
    "fecha_fin": "2026-11-30"
}

```

_Response body: 409 Error: Conflict_

![Evidencia Caso 3](<HU-014/Caso 3/Captura de pantalla_25-11-2026_121354_127.0.0.1.jpeg>)

```

{
  "mensaje": "El profesional ya tiene franjas solapadas en el rango indicado",
  "data": null,
  "success": false
}

```

**CASO 4:**

_Request body:_

```

{
    "profesional_id": "a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
    "sede_id": 3,
    "especialidad_id": 2,
    "fecha_inicio": "2026-11-15",
    "fecha_fin": "2026-11-30"
}

```

_Response body: 422 Error: Unprocessable content_

![Evidencia Caso 4](<HU-014/Caso 4/Captura de pantalla_25-11-2026_121525_127.0.0.1.jpeg>)

```

{
  "mensaje": "El profesional no tiene jornada laboral configurada",
  "data": null,
  "success": false
}

```

**CASO 5:**

_Request body:_

```

{
    "profesional_id": "a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
    "sede_id": 3,
    "especialidad_id": 2,
    "fecha_inicio": "2026-11-15",
    "fecha_fin": "2026-11-30"
}

```

_Response body: 401 Error: Unathorized or 403 Error: Frobidden_

![Evidencia Caso 5](<HU-014/Caso 5/Captura de pantalla_25-11-2026_1203_127.0.0.1.jpeg>)

![Evidencia Caso 5](<HU-014/Caso 5/Captura de pantalla_25-11-2026_12032_127.0.0.1.jpeg>)

```

{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}

```

```

{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}

```

**CASO 6:**

_Request body:_

```

{
    "profesional_id": "falla-externa",
    "sede_id": 3,
    "especialidad_id": 2,
    "fecha_inicio": "2026-11-15",
    "fecha_fin": "2026-11-30"
}

```

_Response body: 503 Error: Service unavailable_

![Evidencia Caso 6](<HU-014/Caso 6/Captura de pantalla_25-11-2026_115840_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible generar la agenda",
  "data": null,
  "success": false
}

```

### 2.11. HU-015: Consultar la disponibilidad de la agenda

**CASO 1:**

_Request body:_

```

{
    "especialidad_id": 4,
    "sede_id": 3,
    "fecha_inicio": "2026-10-15",
    "fecha_fin": "2026-10-30"
}

```

_Response body: 201_

![Evidencia Caso 1](<HU-015/Caso 1/Captura de pantalla_25-11-2026_122252_127.0.0.1.jpeg>)

```

{
  "mensaje": "Operación exitosa: Consultar disponibilidad en la agenda",
  "data": {
    "disponibilidad": [
      {
        "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
        "fecha": "2026-11-16",
        "espacios": [
          {
            "espacio_id": "efb29033-3f4d-4118-8e49-7cd3bd328cad",
            "hora_inicio": "07:00",
            "hora_fin": "07:20"
          },
          {
            "espacio_id": "cc4a5e17-8b48-43c5-b8db-e02a4164ec24",
            "hora_inicio": "07:20",
            "hora_fin": "07:40"
          },
          {
            "espacio_id": "a531c408-c223-4962-beec-2c5396b3f6a0",
            "hora_inicio": "07:40",
            "hora_fin": "08:00"
          },
          {
            "espacio_id": "94300ef0-0d8e-4125-93cc-f312113e0046",
            "hora_inicio": "08:00",
            "hora_fin": "08:20"
          },
          {
            "espacio_id": "3212a20a-4a2a-45b1-82ed-1e1a91403633",
            "hora_inicio": "08:20",
            "hora_fin": "08:40"
          },
          {
            "espacio_id": "cf5ddae7-6af5-4305-8d59-4c4cbe75e80c",
            "hora_inicio": "08:40",
            "hora_fin": "09:00"
          },
          {
            "espacio_id": "598f02f7-1408-45b9-bd57-298595d30205",
            "hora_inicio": "09:00",
            "hora_fin": "09:20"
          },
          {
            "espacio_id": "6de2332b-9e68-4073-b008-c838f518f4a9",
            "hora_inicio": "09:20",
            "hora_fin": "09:40"
          },
          {
            "espacio_id": "43093007-7eaf-4275-88b4-a315948343c1",
            "hora_inicio": "09:40",
            "hora_fin": "10:00"
          },
          {
            "espacio_id": "6de7d6d5-b73a-4ecc-908f-8387888c549e",
            "hora_inicio": "10:00",
            "hora_fin": "10:20"
          },
          {
            "espacio_id": "4c4b12c7-8f0e-45b2-a0a4-83123f85ed7e",
            "hora_inicio": "10:20",
            "hora_fin": "10:40"
          },
          {
            "espacio_id": "c14cc0bd-c063-441e-ae40-9e258d0368b9",
            "hora_inicio": "10:40",
            "hora_fin": "11:00"
          },
          {
            "espacio_id": "a4a31148-c98f-45ef-bc0f-944d32982b5d",
            "hora_inicio": "11:30",
            "hora_fin": "11:50"
          },
          {
            "espacio_id": "f9216021-d682-411c-9988-60fc58ae18e5",
            "hora_inicio": "14:00",
            "hora_fin": "14:20"
          },
          {
            "espacio_id": "de8ef5d0-f448-4e85-be6b-e1f1ba1a2590",
            "hora_inicio": "14:20",
            "hora_fin": "14:40"
          },
          {
            "espacio_id": "1265ec39-775b-4ef1-8083-694f9ec32501",
            "hora_inicio": "14:40",
            "hora_fin": "15:00"
          },
          {
            "espacio_id": "7394b938-7d78-42c3-afaa-6e937a6b44df",
            "hora_inicio": "15:00",
            "hora_fin": "15:20"
          },
          {
            "espacio_id": "58fb24a6-8439-4307-8c86-9560c649b614",
            "hora_inicio": "15:20",
            "hora_fin": "15:40"
          },
          {
            "espacio_id": "94455737-e2b2-400e-992e-d3a81e16d6af",
            "hora_inicio": "15:40",
            "hora_fin": "16:00"
          },
          {
            "espacio_id": "0e1e082b-0d5a-4fb7-9c24-7559fc135fea",
            "hora_inicio": "16:00",
            "hora_fin": "16:20"
          },
          {
            "espacio_id": "5e18a58e-8bd8-4f05-be9c-ec34ab79d291",
            "hora_inicio": "16:20",
            "hora_fin": "16:40"
          },
          {
            "espacio_id": "6acff394-2d0a-40f8-bbc5-5a62c832f4eb",
            "hora_inicio": "16:40",
            "hora_fin": "17:00"
          },
          {
            "espacio_id": "675e4fbf-7999-46d9-8b69-3ad62130eb4e",
            "hora_inicio": "17:00",
            "hora_fin": "17:20"
          },
          {
            "espacio_id": "d72e8218-95f5-4b12-8a95-84af6f576aaf",
            "hora_inicio": "17:20",
            "hora_fin": "17:40"
          },
          {
            "espacio_id": "51e09c13-0a1b-4d1d-9245-788ea5790f96",
            "hora_inicio": "17:40",
            "hora_fin": "18:00"
          }
        ]
      },
      {
        "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
        "fecha": "2026-11-23",
        "espacios": [
          {
            "espacio_id": "8ae313e3-9dc3-4b9e-b123-e3af266af182",
            "hora_inicio": "07:00",
            "hora_fin": "07:20"
          },
          {
            "espacio_id": "06ac072c-8445-4f78-aa16-0cc076ee232e",
            "hora_inicio": "07:20",
            "hora_fin": "07:40"
          },
          {
            "espacio_id": "eaf85ead-6e14-4423-90f4-0aa686f4d10e",
            "hora_inicio": "07:40",
            "hora_fin": "08:00"
          },
          {
            "espacio_id": "b9fd8cfa-b2ee-4cdc-96c9-98eb025ce92e",
            "hora_inicio": "08:00",
            "hora_fin": "08:20"
          },
          {
            "espacio_id": "727f364e-4b23-444b-8591-2d4bf6564da9",
            "hora_inicio": "08:20",
            "hora_fin": "08:40"
          },
          {
            "espacio_id": "171d3f31-9be6-42fc-a989-9550caa787f5",
            "hora_inicio": "08:40",
            "hora_fin": "09:00"
          },
          {
            "espacio_id": "a32414cd-a9c2-47e8-a128-aac0c49406ee",
            "hora_inicio": "09:00",
            "hora_fin": "09:20"
          },
          {
            "espacio_id": "d258334a-5cb5-44c4-8cab-1afaf47fadf6",
            "hora_inicio": "09:20",
            "hora_fin": "09:40"
          },
          {
            "espacio_id": "317ff81b-5aa6-4b59-8712-39a7bbe3b5a2",
            "hora_inicio": "09:40",
            "hora_fin": "10:00"
          },
          {
            "espacio_id": "0bb1c5c6-366d-4164-93b3-5ff863f75af5",
            "hora_inicio": "10:00",
            "hora_fin": "10:20"
          },
          {
            "espacio_id": "d09bff7b-1972-4db6-bf25-f667de26c0f2",
            "hora_inicio": "10:20",
            "hora_fin": "10:40"
          },
          {
            "espacio_id": "ed32170e-0e73-486d-8ee0-cb36c0dbf446",
            "hora_inicio": "10:40",
            "hora_fin": "11:00"
          },
          {
            "espacio_id": "61c17557-d6bf-444f-bd1c-904ac8a0a491",
            "hora_inicio": "11:30",
            "hora_fin": "11:50"
          },
          {
            "espacio_id": "082c3806-0795-4afd-a464-3bf1b00c1a19",
            "hora_inicio": "14:00",
            "hora_fin": "14:20"
          },
          {
            "espacio_id": "40b88f9f-e004-4a3c-a2ba-67b348637621",
            "hora_inicio": "14:20",
            "hora_fin": "14:40"
          },
          {
            "espacio_id": "0be4947f-9109-4abf-8b57-a76f99f014a0",
            "hora_inicio": "14:40",
            "hora_fin": "15:00"
          },
          {
            "espacio_id": "f35d2a06-afcc-4e3e-9be6-6058cc3a9588",
            "hora_inicio": "15:00",
            "hora_fin": "15:20"
          },
          {
            "espacio_id": "829abc9f-69dc-48cd-9041-2ee756ecb0ee",
            "hora_inicio": "15:20",
            "hora_fin": "15:40"
          },
          {
            "espacio_id": "4500dbad-6cf0-4aef-83fc-9c305ce12ade",
            "hora_inicio": "15:40",
            "hora_fin": "16:00"
          },
          {
            "espacio_id": "e64e774d-c85e-4eb5-aa2c-712c5b2fb5e9",
            "hora_inicio": "16:00",
            "hora_fin": "16:20"
          },
          {
            "espacio_id": "3668dabc-3548-4dfe-8655-e135e1f8d9b9",
            "hora_inicio": "16:20",
            "hora_fin": "16:40"
          },
          {
            "espacio_id": "5a11fdc7-cf3d-493b-ac68-e68fdea1716d",
            "hora_inicio": "16:40",
            "hora_fin": "17:00"
          },
          {
            "espacio_id": "03d363f7-1ce5-467c-98ef-6dc765f3e118",
            "hora_inicio": "17:00",
            "hora_fin": "17:20"
          },
          {
            "espacio_id": "05b7e1db-75cf-4c53-8ace-7d8f282ca376",
            "hora_inicio": "17:20",
            "hora_fin": "17:40"
          },
          {
            "espacio_id": "cffc7e67-1912-4443-95ed-d06172d06108",
            "hora_inicio": "17:40",
            "hora_fin": "18:00"
          }
        ]
      },
      {
        "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
        "fecha": "2026-11-30",
        "espacios": [
          {
            "espacio_id": "8fff7fb0-ba30-44b7-bf74-4b7691aafa69",
            "hora_inicio": "07:00",
            "hora_fin": "07:20"
          },
          {
            "espacio_id": "bc403666-81fa-4589-80d1-96b9179ee190",
            "hora_inicio": "07:20",
            "hora_fin": "07:40"
          },
          {
            "espacio_id": "57b2fee6-8a8b-44f2-89c1-96f46dc18de8",
            "hora_inicio": "07:40",
            "hora_fin": "08:00"
          },
          {
            "espacio_id": "b12e0663-ebe0-4db3-9832-a2de276ac5cf",
            "hora_inicio": "08:00",
            "hora_fin": "08:20"
          },
          {
            "espacio_id": "84e8b9ef-a62f-429e-b1fe-7a4ee47fb062",
            "hora_inicio": "08:20",
            "hora_fin": "08:40"
          },
          {
            "espacio_id": "dbd076f0-7b06-4cd3-bf04-67390ae8afb1",
            "hora_inicio": "08:40",
            "hora_fin": "09:00"
          },
          {
            "espacio_id": "d0288376-ec05-4164-8f4c-79254e028795",
            "hora_inicio": "09:00",
            "hora_fin": "09:20"
          },
          {
            "espacio_id": "ae6068a9-80c9-4bd1-9437-bf44177f9848",
            "hora_inicio": "09:20",
            "hora_fin": "09:40"
          },
          {
            "espacio_id": "6598bd15-05c8-4d86-bbde-7718d6aed445",
            "hora_inicio": "09:40",
            "hora_fin": "10:00"
          },
          {
            "espacio_id": "f06aa20c-c97b-448d-b530-f0e7f29bd3b9",
            "hora_inicio": "10:00",
            "hora_fin": "10:20"
          },
          {
            "espacio_id": "f5822cf0-d1c5-4b02-9ea7-bdb50be662d3",
            "hora_inicio": "10:20",
            "hora_fin": "10:40"
          },
          {
            "espacio_id": "eccdf475-5876-4a4a-9230-195db7993d8b",
            "hora_inicio": "10:40",
            "hora_fin": "11:00"
          },
          {
            "espacio_id": "150551ff-be2c-446b-9776-a3bae47ef411",
            "hora_inicio": "11:30",
            "hora_fin": "11:50"
          },
          {
            "espacio_id": "afb9a4ab-4819-4ed2-bd87-192c77f9ed0e",
            "hora_inicio": "14:00",
            "hora_fin": "14:20"
          },
          {
            "espacio_id": "65e65655-2a6d-4a98-a994-f1e572835214",
            "hora_inicio": "14:20",
            "hora_fin": "14:40"
          },
          {
            "espacio_id": "1adac1a0-5f35-473d-924f-83bd4c2fa1e1",
            "hora_inicio": "14:40",
            "hora_fin": "15:00"
          },
          {
            "espacio_id": "347f69bc-ba16-4f13-b059-1796feef3002",
            "hora_inicio": "15:00",
            "hora_fin": "15:20"
          },
          {
            "espacio_id": "6da586bf-f463-425b-b6f4-2203bb558a25",
            "hora_inicio": "15:20",
            "hora_fin": "15:40"
          },
          {
            "espacio_id": "c18582c3-eb29-4787-a494-18f52f3d3d2c",
            "hora_inicio": "15:40",
            "hora_fin": "16:00"
          },
          {
            "espacio_id": "15f930c9-9a8e-4161-b136-31e5655f3e6d",
            "hora_inicio": "16:00",
            "hora_fin": "16:20"
          },
          {
            "espacio_id": "9002fdc4-8cda-4bf6-8974-d8b4b751bf67",
            "hora_inicio": "16:20",
            "hora_fin": "16:40"
          },
          {
            "espacio_id": "395ccb3e-4cbc-4166-bd74-21bdb8c84db2",
            "hora_inicio": "16:40",
            "hora_fin": "17:00"
          },
          {
            "espacio_id": "fb008935-e311-44e7-923a-a278a1fd3cfb",
            "hora_inicio": "17:00",
            "hora_fin": "17:20"
          },
          {
            "espacio_id": "dcf8617f-b16f-4f13-8e8a-ef58a4378734",
            "hora_inicio": "17:20",
            "hora_fin": "17:40"
          },
          {
            "espacio_id": "c075049a-5011-430f-b5e3-92fe553aadb7",
            "hora_inicio": "17:40",
            "hora_fin": "18:00"
          }
        ]
      },
      {
        "profesional_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
        "fecha": "2026-11-16",
        "espacios": [
          {
            "espacio_id": "38116eee-99a4-4ce5-8151-9e8ba7dd363b",
            "hora_inicio": "07:00",
            "hora_fin": "07:20"
          },
          {
            "espacio_id": "023d1deb-01a5-4ad0-a5f0-50c9eaa17b10",
            "hora_inicio": "07:20",
            "hora_fin": "07:40"
          },
          {
            "espacio_id": "8f495a24-3aa5-4cd4-a345-66d1bc7ff588",
            "hora_inicio": "07:40",
            "hora_fin": "08:00"
          },
          {
            "espacio_id": "a08286ea-78a7-48c0-9f82-ab97aec15d48",
            "hora_inicio": "08:00",
            "hora_fin": "08:20"
          },
          {
            "espacio_id": "579208fc-28be-4e53-a210-c65f07b8a5f1",
            "hora_inicio": "08:20",
            "hora_fin": "08:40"
          },
          {
            "espacio_id": "f69d4033-c747-40aa-9e83-4bb23effd648",
            "hora_inicio": "08:40",
            "hora_fin": "09:00"
          },
          {
            "espacio_id": "eaed37b0-2035-4fb5-afb5-74ef52a20dc8",
            "hora_inicio": "09:00",
            "hora_fin": "09:20"
          },
          {
            "espacio_id": "d01767b7-67ef-40a4-93f8-7e1f082a8ad1",
            "hora_inicio": "09:20",
            "hora_fin": "09:40"
          },
          {
            "espacio_id": "62e4f7a0-a648-4575-a48e-bc60aa0459e9",
            "hora_inicio": "09:40",
            "hora_fin": "10:00"
          },
          {
            "espacio_id": "4edf89d9-775f-4be5-ac03-29df2ccc763b",
            "hora_inicio": "10:00",
            "hora_fin": "10:20"
          },
          {
            "espacio_id": "ae56d7d1-81c2-46db-8a78-05054570cdfc",
            "hora_inicio": "10:20",
            "hora_fin": "10:40"
          },
          {
            "espacio_id": "b2433abb-5c33-448d-a5bb-69d69c789eb1",
            "hora_inicio": "10:40",
            "hora_fin": "11:00"
          },
          {
            "espacio_id": "1c529ee3-71c5-4a95-ae95-842c815dec4e",
            "hora_inicio": "11:30",
            "hora_fin": "11:50"
          },
          {
            "espacio_id": "443e4048-f093-4ee6-88e8-ec5d0424c0cb",
            "hora_inicio": "14:00",
            "hora_fin": "14:20"
          },
          {
            "espacio_id": "693c1a5d-0476-4007-97e9-86cac578e65d",
            "hora_inicio": "14:20",
            "hora_fin": "14:40"
          },
          {
            "espacio_id": "2201f18a-13d7-4c5f-bcb6-02c0392dbeec",
            "hora_inicio": "14:40",
            "hora_fin": "15:00"
          },
          {
            "espacio_id": "5fd83397-5bd0-417c-b9ec-0e52465a7dca",
            "hora_inicio": "15:00",
            "hora_fin": "15:20"
          },
          {
            "espacio_id": "6c509480-cd8e-425a-9019-54622153c43a",
            "hora_inicio": "15:20",
            "hora_fin": "15:40"
          },
          {
            "espacio_id": "637a8016-d0b7-4a2e-994d-de2c861d6cf1",
            "hora_inicio": "15:40",
            "hora_fin": "16:00"
          },
          {
            "espacio_id": "08e3526e-1b39-4d86-80f9-c2a8dfd89a2e",
            "hora_inicio": "16:00",
            "hora_fin": "16:20"
          },
          {
            "espacio_id": "77701451-759b-4fd7-9696-71c4048f4c16",
            "hora_inicio": "16:20",
            "hora_fin": "16:40"
          },
          {
            "espacio_id": "e2caf71a-c941-4fa9-ab43-da58b71aab92",
            "hora_inicio": "16:40",
            "hora_fin": "17:00"
          },
          {
            "espacio_id": "f2d0708e-80df-4619-b797-de19158d5e92",
            "hora_inicio": "17:00",
            "hora_fin": "17:20"
          },
          {
            "espacio_id": "c1487e00-0d28-49d4-94da-24814895bcd0",
            "hora_inicio": "17:20",
            "hora_fin": "17:40"
          },
          {
            "espacio_id": "df27ac5b-b7a0-4541-a87b-e19f26cd27fd",
            "hora_inicio": "17:40",
            "hora_fin": "18:00"
          }
        ]
      },
      {
        "profesional_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
        "fecha": "2026-11-23",
        "espacios": [
          {
            "espacio_id": "ce67f370-2ee5-4750-a7d6-a4331ba9e557",
            "hora_inicio": "07:00",
            "hora_fin": "07:20"
          },
          {
            "espacio_id": "db92129f-9515-4555-975e-47b740202b71",
            "hora_inicio": "07:20",
            "hora_fin": "07:40"
          },
          {
            "espacio_id": "8de22062-bca8-4673-b37e-da2be17ab2cc",
            "hora_inicio": "07:40",
            "hora_fin": "08:00"
          },
          {
            "espacio_id": "13df53a0-096a-48f1-a963-97cb5ae994f5",
            "hora_inicio": "08:00",
            "hora_fin": "08:20"
          },
          {
            "espacio_id": "c088bebe-b66e-40c1-beef-a72a14b79358",
            "hora_inicio": "08:20",
            "hora_fin": "08:40"
          },
          {
            "espacio_id": "ece3f2cf-6752-462f-9d52-de2e1117a2d4",
            "hora_inicio": "08:40",
            "hora_fin": "09:00"
          },
          {
            "espacio_id": "b0b602aa-3543-4172-9bea-b0e4aedbf7e1",
            "hora_inicio": "09:00",
            "hora_fin": "09:20"
          },
          {
            "espacio_id": "6609297b-de5b-4456-85ac-2e078239f4a7",
            "hora_inicio": "09:20",
            "hora_fin": "09:40"
          },
          {
            "espacio_id": "3bbb86b9-9abc-4cdb-8f84-db1e1ee28f3a",
            "hora_inicio": "09:40",
            "hora_fin": "10:00"
          },
          {
            "espacio_id": "754721d9-aa1e-4fb0-acc9-cd682ede5a4e",
            "hora_inicio": "10:00",
            "hora_fin": "10:20"
          },
          {
            "espacio_id": "768f75ce-7335-4ec3-9dc9-63958e06c6ef",
            "hora_inicio": "10:20",
            "hora_fin": "10:40"
          },
          {
            "espacio_id": "6f945b79-28ad-4579-a7c2-fbf703bf74a5",
            "hora_inicio": "10:40",
            "hora_fin": "11:00"
          },
          {
            "espacio_id": "faa2fdd3-ed93-47a3-9e82-c71b3605df35",
            "hora_inicio": "11:30",
            "hora_fin": "11:50"
          },
          {
            "espacio_id": "3d4f90d8-833f-45ac-ab1c-4759da22d3f4",
            "hora_inicio": "14:00",
            "hora_fin": "14:20"
          },
          {
            "espacio_id": "afdb1f9d-47d3-48a7-8a63-6534360b49e6",
            "hora_inicio": "14:20",
            "hora_fin": "14:40"
          },
          {
            "espacio_id": "78b57178-34e2-4f09-b33e-6750fb84a963",
            "hora_inicio": "14:40",
            "hora_fin": "15:00"
          },
          {
            "espacio_id": "6ee36d8b-3507-46c2-ae09-a05137272881",
            "hora_inicio": "15:00",
            "hora_fin": "15:20"
          },
          {
            "espacio_id": "8870d90c-9cfc-4a44-b886-a71488c26f3f",
            "hora_inicio": "15:20",
            "hora_fin": "15:40"
          },
          {
            "espacio_id": "9f1d0461-6604-46e7-a711-8878a13f6bc5",
            "hora_inicio": "15:40",
            "hora_fin": "16:00"
          },
          {
            "espacio_id": "d1d610a9-ecb9-40b8-8ebd-513f50180eb7",
            "hora_inicio": "16:00",
            "hora_fin": "16:20"
          },
          {
            "espacio_id": "ad957a1e-221a-4e7d-976e-9116a5b362cc",
            "hora_inicio": "16:20",
            "hora_fin": "16:40"
          },
          {
            "espacio_id": "f111a7c3-65fe-45c3-bdd3-542d120c4038",
            "hora_inicio": "16:40",
            "hora_fin": "17:00"
          },
          {
            "espacio_id": "29070518-8295-4df7-bb02-707e937cf764",
            "hora_inicio": "17:00",
            "hora_fin": "17:20"
          },
          {
            "espacio_id": "ae8ec639-6095-4f22-9144-8b7011097c33",
            "hora_inicio": "17:20",
            "hora_fin": "17:40"
          },
          {
            "espacio_id": "93339a3b-b107-48ab-af9b-8c31795c6d17",
            "hora_inicio": "17:40",
            "hora_fin": "18:00"
          }
        ]
      },
      {
        "profesional_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
        "fecha": "2026-11-30",
        "espacios": [
          {
            "espacio_id": "6ca002e1-9a5c-4acd-97a5-4e670f18b7d9",
            "hora_inicio": "07:00",
            "hora_fin": "07:20"
          },
          {
            "espacio_id": "802189be-9fa2-4230-8153-e0d393b96af4",
            "hora_inicio": "07:20",
            "hora_fin": "07:40"
          },
          {
            "espacio_id": "3c6e21f1-7c17-48ea-b531-bc5ece784483",
            "hora_inicio": "07:40",
            "hora_fin": "08:00"
          },
          {
            "espacio_id": "2402fc41-6009-46e6-ba43-c81f533cd011",
            "hora_inicio": "08:00",
            "hora_fin": "08:20"
          },
          {
            "espacio_id": "c39b6987-49af-43c8-a5ee-8da159166317",
            "hora_inicio": "08:20",
            "hora_fin": "08:40"
          },
          {
            "espacio_id": "5ec47b18-85ad-43ec-8c25-810720e0eaa2",
            "hora_inicio": "08:40",
            "hora_fin": "09:00"
          },
          {
            "espacio_id": "493577db-5b70-4dba-8475-ff33ba607852",
            "hora_inicio": "09:00",
            "hora_fin": "09:20"
          },
          {
            "espacio_id": "fd6df50e-365d-4cfe-8a34-757d9c6c69a7",
            "hora_inicio": "09:20",
            "hora_fin": "09:40"
          },
          {
            "espacio_id": "de2fa498-b1de-4413-88a7-3f3fd66438ff",
            "hora_inicio": "09:40",
            "hora_fin": "10:00"
          },
          {
            "espacio_id": "c114ff71-7113-4395-bdd5-1046fa339f0b",
            "hora_inicio": "10:00",
            "hora_fin": "10:20"
          },
          {
            "espacio_id": "661d0d9e-f3b6-4c34-9c1e-4706c25e5322",
            "hora_inicio": "10:20",
            "hora_fin": "10:40"
          },
          {
            "espacio_id": "7c7b5bc3-33a2-4554-9f45-fb413bfe930d",
            "hora_inicio": "10:40",
            "hora_fin": "11:00"
          },
          {
            "espacio_id": "92f17b5d-5d1c-4536-b89d-c2c8f8aecdff",
            "hora_inicio": "11:30",
            "hora_fin": "11:50"
          },
          {
            "espacio_id": "0c0a27af-2229-400e-b634-59a2fe408e41",
            "hora_inicio": "14:00",
            "hora_fin": "14:20"
          },
          {
            "espacio_id": "97f9a35b-1604-49b3-a2ef-f1c2d6dc52de",
            "hora_inicio": "14:20",
            "hora_fin": "14:40"
          },
          {
            "espacio_id": "87a7884d-9f99-419b-add3-4b9af6267d3d",
            "hora_inicio": "14:40",
            "hora_fin": "15:00"
          },
          {
            "espacio_id": "fb046551-a160-4847-b66f-fbc901803193",
            "hora_inicio": "15:00",
            "hora_fin": "15:20"
          },
          {
            "espacio_id": "22e30e93-5539-4f71-8ce5-5654a5f8af2f",
            "hora_inicio": "15:20",
            "hora_fin": "15:40"
          },
          {
            "espacio_id": "ec4c8cdb-6e0f-4741-a10a-b317690cd58e",
            "hora_inicio": "15:40",
            "hora_fin": "16:00"
          },
          {
            "espacio_id": "9bd4285f-8062-427e-bda0-0c120ea7ad1e",
            "hora_inicio": "16:00",
            "hora_fin": "16:20"
          },
          {
            "espacio_id": "f8c644c4-10fc-49e9-82de-a29caaa73bb2",
            "hora_inicio": "16:20",
            "hora_fin": "16:40"
          },
          {
            "espacio_id": "70084464-182f-4373-bc3b-c31f80664e9e",
            "hora_inicio": "16:40",
            "hora_fin": "17:00"
          },
          {
            "espacio_id": "75e7bff7-586e-4a59-8a20-75c8a1b34f63",
            "hora_inicio": "17:00",
            "hora_fin": "17:20"
          },
          {
            "espacio_id": "8b95d6b3-cb3f-4c65-bc3c-582701ab652d",
            "hora_inicio": "17:20",
            "hora_fin": "17:40"
          },
          {
            "espacio_id": "01e1cf94-96ab-4c23-af40-a84d265e5080",
            "hora_inicio": "17:40",
            "hora_fin": "18:00"
          }
        ]
      }
    ]
  },
  "success": true
}

```

**CASO 2:**

_Request body:_

```

{
    "especialidad_id": ,
    "sede_id": ,
    "fecha_inicio": "",
    "fecha_fin": ""
}

```

_Response body: 400 Error: Bad request_

![Evidencia Caso 2](<HU-015/Caso 2/Captura de pantalla_29-11-2026_16129_127.0.0.1.jpeg>)

```

{
  "mensaje": "El campo 'especialidad_id' es obligatorio",
  "data": null,
  "success": false
}

```

**CASO 3:**

_Request body:_

```

{
    "especialidad_id": 4,
    "sede_id": 3,
    "fecha_inicio": "2026-10-15",
    "fecha_fin": "2026-10-30"
}

```

_Response body: 200_

![Evidencia Caso 3](<HU-015/Caso 3/Captura de pantalla_25-11-2026_123217_127.0.0.1.jpeg>)

```

{
  "mensaje": "No existen espacios disponibles para los criterios indicados",
  "data": {
    "disponibilidad": []
  },
  "success": false
}

```

**CASO 4:**

_Request body:_

```

{
    "especialidad_id": 4,
    "sede_id": 3,
    "fecha_inicio": "2026-10-15",
    "fecha_fin": "2026-06-30"
}

```

_Response body: 400 Error: Bad request_

![Evidencia Caso 4](<HU-015/Caso 4/Captura de pantalla_25-11-2026_123430_127.0.0.1.jpeg>)

```

{
  "mensaje": "Error en el campo 'fecha_fin': Input should be a valid date or datetime, input is too short",
  "data": null,
  "success": false
}

```

**CASO 5:**

_Request body:_

```

{
    "especialidad_id": 4,
    "sede_id": 3,
    "fecha_inicio": "2026-11-15",
    "fecha_fin": "2026-11-30"
}

```

_Response body: 401 Error: Unathorized or 403 Error: Frobidden_

![Evidencia Caso 5](<HU-015/Caso 5/Captura de pantalla_25-11-2026_12205_127.0.0.1.jpeg>)

![Evidencia Caso 5](<HU-015/Caso 5/Captura de pantalla_25-11-2026_121944_127.0.0.1.jpeg>)

```

{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}

```

```

{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}

```

**CASO 6:**

_Request body:_

```

{
    "especialidad_id": 99999999,
    "sede_id": 3,
    "fecha_inicio": "2026-11-15",
    "fecha_fin": "2026-11-30"
}

```

_Response body: 503 Error: Service unavailable_

![Evidencia Caso 6](<HU-015/Caso 6/Captura de pantalla_25-11-2026_12211_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible consultar la disponibilidad de la agenda",
  "data": null,
  "success": false
}

```

### 2.12. HU-018: Agendar una cita médica

**CASO 1:**

_Request body:_

```

{
    "paciente_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
    "espacio_id": "efb29033-3f4d-4118-8e49-7cd3bd328cad"
}

```

_Response body: 201_

![Evidencia Caso 1](<HU-018/Caso 1/Captura de pantalla_25-11-2026_124157_127.0.0.1.jpeg>)

```

{
  "mensaje": "Operación exitosa: Agendar una cita médica",
  "data": {
    "cita_id": "f282f727-0893-4a43-9204-ba32f5b4701b",
    "estado": "Reservada",
    "fecha": "2026-11-16",
    "hora_inicio": "07:00",
    "profesional_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "sede_id": 3
  },
  "success": true
}

```

**CASO 2:**

_Request body:_

```

{
    "paciente_id": 2457,
    "espacio_id": "efb29033-3f4d-4118-8e49-7cd3bd328cad"
}

```

```

{
    "paciente_id": "",
    "espacio_id": "efb29033-3f4d-4118-8e49-7cd3bd328cad"
}

```

_Response body: 400 Error: Bad request_

![Evidencia Caso 2](<HU-018/Caso 2/Captura de pantalla_25-11-2026_12433_127.0.0.1.jpeg>)

![Evidencia Caso 2](<HU-018/Caso 2/Captura de pantalla_25-11-2026_124242_127.0.0.1.jpeg>)

```

{
  "mensaje": "El campo 'paciente_id' es obligatorio o muy corto",
  "data": null,
  "success": false
}

```

```

{
  "mensaje": "Error en el campo 'paciente_id': Input should be a valid string",
  "data": null,
  "success": false
}

```

**CASO 3:**

_Request body:_

```

{
    "paciente_id": "a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
    "espacio_id": "efb29033-3f4d-4118-8e49-7cd3bd328cad"
}

```

_Response body: 422 Error: Unprocessable content_

![Evidencia Caso 3](<HU-018/Caso 3/Captura de pantalla_25-11-2026_124718_127.0.0.1.jpeg>)

```

{
  "mensaje": "La reserva en línea está suspendida por inasistencias acumuladas",
  "data": null,
  "success": false
}

```

**CASO 4:**

_Request body:_

```

{
    "paciente_id": "f5e4d3c2-1b0a-9f8e-7d6c-5b4a3f2e1d0c",
    "espacio_id": "94300ef0-0d8e-4125-93cc-f312113e0046"
}

```

_Response body: 409 Error: Conflict_

![Evidencia Caso 4](<HU-018/Caso 4/Captura de pantalla_25-11-2026_125052_127.0.0.1.jpeg>)

```

{
  "mensaje": "El espacio seleccionado ya no está disponible",
  "data": null,
  "success": false
}

```

**CASO 5:**

_Request body:_

```

{
    "paciente_id": "f5e4d3c2-1b0a-9f8e-7d6c-5b4a3f2e1d0c",
    "espacio_id": "4c4b12c7-8f0e-45b2-a0a4-83123f85ed7e"
}

```

_Response body: 422 Error: Unprocessable content_

![Evidencia Caso 5](<HU-018/Caso 5/Captura de pantalla_25-11-2026_12552_127.0.0.1.jpeg>)

```

{
  "mensaje": "No es posible agendar con cargo a la EPS: convenio suspendido",
  "data": null,
  "success": false
}

```

**CASO 6:**

_Request body:_

```

{
    "paciente_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
    "espacio_id": "c0a8012e-5b1f-4d7a-9a3e-2f6b8d1c4e90"
}

```

_Response body: 401 Error: Unathorized or 403 Error: Frobidden_

![Evidencia Caso 6](<HU-018/Caso 6/Captura de pantalla_25-11-2026_12399_127.0.0.1.jpeg>)

![Evidencia Caso 6](<HU-018/Caso 6/Captura de pantalla_25-11-2026_123953_127.0.0.1.jpeg>)

```

{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}

```

```

{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}

```

**CASO 7:**

_Request body:_

```

{
    "paciente_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
    "espacio_id": "c0a8012e-5b1f-4d7a-9a3e-2f6b8d1c4e90"
}

```

_Response body: 503 Error: Service unavailable_

![Evidencia Caso 7](<HU-018/Caso 7/Captura de pantalla_25-11-2026_123659_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible agendar la cita",
  "data": null,
  "success": false
}

```

### 2.13. HU-019: Reprogramar o cancelar una cita médica

**CASO 1:**

**cita_id:** 0005c19d-933d-41a9-97d0-49faf37bac3b

_Request body:_

```

{
  "nuevo_espacio_id": "281d6f14-c9f1-4da1-9452-e38e0340f3d3"
}

```

_Response body: 200_

![Evidencia Caso 1](<HU-019/Caso 1/Captura de pantalla_16-11-2026_145748_127.0.0.1.jpeg>)

```

{
  "mensaje": "Operación exitosa: Reprogramar una cita médica",
  "data": {
    "cita_id": "0005c19d-933d-41a9-97d0-49faf37bac3b",
    "estado": "Reservada",
    "nuevo_espacio_id": "281d6f14-c9f1-4da1-9452-e38e0340f3d3"
  },
  "success": true
}

```

**CASO 2:**

**cita_id:** deb6e910-4ff5-4e7b-aeda-14ce54a72716

_Request body:_

```

{
    "nuevo_espacio_id": "No puedo asistir"
}

```

_Response body: 200_

![Evidencia Caso 2](<HU-019/Caso 2/Captura de pantalla_26-11-2026_113359_127.0.0.1.jpeg>)

```

{
  "mensaje": "Operación exitosa: Cancelar una cita médica",
  "data": {
    "cita_id": "deb6e910-4ff5-4e7b-aeda-14ce54a72716",
    "estado": "Cancelada",
    "espacio_liberado": true
  },
  "success": true
}

```

**CASO 3:**

**cita_id:** deb6e910-4ff5-4e7b-aeda-14ce54a72716

_Request body:_

```

{
    "nuevo_espacio_id": ""
}

```

_Response body: 400 Error: Bad request_

![Evidencia Caso 3](<HU-019/Caso 3/Captura de pantalla_26-11-2026_113359_127.0.0.1.jpeg>)

```

{
  "mensaje": "Error en el campo '25': JSON decode error",
  "data": null,
  "success": false
}

```

**CASO 4:**

**cita_id:** 4e078eff-2b59-4d59-8a98-5aec3be36345

_Request body:_

```

{
    "nuevo_espacio_id": "bb6c7e4a-7eca-4edc-9d2e-43feac54e4e8"
}

```

_Response body: 422 Error: Unprocessable content_

![Evidencia Caso 4](<HU-019/Caso 4/Captura de pantalla_30-11-2026_174422_127.0.0.1.jpeg>)

```

{
  "mensaje": "La cita solo puede modificarse con mínimo 2 horas de anticipación",
  "data": null,
  "success": false
}

```

**CASO 5:**

**cita_id:** 4e078eff-2b59-4d59-8a98-5aec3be36345

_Request body:_

```

{
    "nuevo_espacio_id": "bb6c7e4a-7eca-4edc-9d2e-43feac54e4e8"
}

```

_Response body: 409 Error: Conflict_

![Evidencia Caso 5](<HU-019/Caso 5/Captura de pantalla_26-11-2026_114055_127.0.0.1.jpeg>)

```

{
  "mensaje": "El espacio seleccionado ya no está disponible",
  "data": null,
  "success": false
}

```

**CASO 6:**

_Request body:_

**cita_id:** 234567890

```

{
    "nuevo_espacio_id": "bb6c7e4a-7eca-4edc-9d2e-43feac54e4e8"
}

```

_Response body: 401 Error: Unathorized or 403 Error: Frobidden_

![Evidencia Caso 6](<HU-019/Caso 6/Captura de pantalla_30-11-2026_17504_127.0.0.1.jpeg>)

![Evidencia Caso 6](<HU-019/Caso 6/Captura de pantalla_30-11-2026_174936_127.0.0.1.jpeg>)

```

{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}

```

```

{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}

```

**CASO 7:**

_Request body:_

**cita_id:** falla-externa

```

{
    "motivo": "No puedo asistir"
}

```

_Response body: 503 Error: Service unavailable_

![Evidencia Caso 7](<HU-019/Caso 7/Captura de pantalla_30-11-2026_174651_127.0.0.1.jpeg>)

![Evidencia Caso 7](<HU-019/Caso 7/Captura de pantalla_30-11-2026_174715_127.0.0.1.jpeg>)

![Evidencia Caso 7](<HU-019/Caso 7/Captura de pantalla_30-11-2026_174758_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible reprogramar o cancelar la cita",
  "data": null,
  "success": false
}

```

```

{
  "mensaje": "No fue posible agendar la cita",
  "data": null,
  "success": false
}

```

### 2.14. HU-020: Confirmar la llegada del paciente (check-in)

**CASO 1:**

_Request body:_

**cita_id:** 4e078eff-2b59-4d59-8a98-5aec3be36345

_Response body: 200_

![Evidencia Caso 1](<HU-020/Caso 1/Captura de pantalla_30-11-2026_175124_127.0.0.1.jpeg>)

```

{
  "mensaje": "Operación exitosa: Confirmar la llegada del paciente",
  "data": {
    "cita_id": "4e078eff-2b59-4d59-8a98-5aec3be36345",
    "estado": "En Sala",
    "hora_llegada": "2026-11-30T17:51:11"
  },
  "success": true
}

```

**CASO 2:**

_Request body:_

**cita_id:**

_Response body: 400 Error: Bad request_

![Evidencia Caso 2](<HU-020/Caso 2/Captura de pantalla_29-11-2026_162359_127.0.0.1.jpeg>)

```

{
  "mensaje": "El formato del campo cita_id no es válido",
  "data": null,
  "success": false
}

```

**CASO 3:**

_Request body:_

**cita_id:** dcba33da-92cb-4a44-a792-e74f8b4452e8

_Response body: 422_

![Evidencia Caso 3](<HU-020/Caso 3/Captura de pantalla_30-10-2026_175755_127.0.0.1.jpeg>)

```

{
  "mensaje": "El check-in solo puede realizarse el día programado de la cita",
  "data": null,
  "success": false
}

```

**CASO 4:**

_Request body:_

**cita_id:** dcba33da-92cb-4a44-a792-e74f8b4452e8

_Response body: 404 Error: Not found_

![Evidencia Caso 4](<HU-020/Caso 4/Captura de pantalla_30-10-2026_175942_127.0.0.1.jpeg>)

```

{
  "mensaje": "No se encontró una cita activa con el identificador indicado",
  "data": null,
  "success": false
}

```

**CASO 5:**

_Request body:_

**cita_id:** dcba33da-92cb-4a44-a792-e74f8b4452e8

_Response body: 401 Error: Unathorized or 403 Error: Frobidden_

![Evidencia Caso 5](<HU-020/Caso 5/Captura de pantalla_26-11-2026_12315_127.0.0.1.jpeg>)

![Evidencia Caso 5](<HU-020/Caso 5/Captura de pantalla_26-11-2026_12344_127.0.0.1.jpeg>)

```

{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}

```

```

{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}

```

**CASO 6:**

_Request body:_

**cita_id:** 4e078eff-2b59-4d59-8a98-5aec3be36345

_Response body: 503 Error: Service unavailable_

![Evidencia Caso 6](<HU-020/Caso 6/Captura de pantalla_30-10-2026_18038_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible registrar la llegada del paciente",
  "data": null,
  "success": false
}

```

### 2.15. HU-031: Autenticarse y validar permisos por rol

**CASO 1:**

_Request body:_

```

{
  "email": "andres.perez@clinica.com",
  "password": "Clave12345!"
}

```

_Response body: 200_

![Evidencia Caso 1](<HU-031/Caso 1/Captura de pantalla_26-11-2026_122435_127.0.0.1.jpeg>)

```

{
  "mensaje": "Operación exitosa: Generar token JWT",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI3ZDJlOWE0MC0xYzExLTRhM2UtOGY1NS0wZTJiN2M2ZDFhMjIiLCJlbWFpbCI6ImFuZHJlcy5wZXJlekBjbGluaWNhLmNvbSIsInJvbGVzIjpbIk1FRElDTyJdLCJpYXQiOjE3OTU3MTM4MjMsImV4cCI6MTc5NTcxNDcyM30.XwNCptQwivnZgmbODNMatJk_73VK-DvSoYNTDXHOCpA",
    "token_type": "Bearer",
    "expires_in": 900,
    "roles": [
      "MEDICO"
    ]
  },
  "success": true
}

```

**CASO 2:**

_Request body:_

**access_token:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9eyJzdWIiOiI3ZDJlOWE0MC0xYzExLTRhM2UtOGY1NS0wZTJiN2M2ZDFhMjIiLCJlbWFpbCI6ImFuZHJlcy5wZXJlekBjbGluaWNhLmNvSIsInJvbGVzIjpbIk1FRElDTyJdLCJpYXQiOjE3OTU5ODc0ODYsImV4cCI6MTc5NTk4ODM4Nn0.\_1dmyQrNUySxT2Gk9e_Lol889H4WvhWi8fBCz6Qs4uE

**rol_requerido:** MEDICO

_Response body: 400 Error: Bad request_

![Evidencia Caso 2](<HU-031/Caso 2/Captura de pantalla_29-11-2026_162528_127.0.0.1.jpeg>)

```

{
  "mensaje": "Operación exitosa: Validar los permisos de rol",
  "data": {
    "autorizado": true,
    "usuario_id": "7d2e9a40-1c11-4a3e-8f55-0e2b7c6d1a22",
    "roles": [
      "MEDICO"
    ]
  },
  "success": true
}

```

**CASO 3:**

_Request body:_

```

{
  "email":
  "password": "Clave"
}

```

_Response body: 400 Error: Bad request_

![Evidencia Caso 3](<HU-031/Caso 3/Captura de pantalla_26-11-2026_12321_127.0.0.1.jpeg>)

```

{
  "mensaje": "Error en el campo '26': JSON decode error",
  "data": null,
  "success": false
}

```

**CASO 4:**

_Request body:_

```

{
  "email": "andres.perez@clinica.com",
  "password": "Clave"
}

```

_Response body: 401 Error: Unauthorized_

![Evidencia Caso 4](<HU-031/Caso 4/Captura de pantalla_26-11-2026_124939_127.0.0.1.jpeg>)

```

{
  "mensaje": "Credenciales incorrectas",
  "data": null,
  "success": false
}

```

**CASO 5:**

_Request body:_

```

{
  "email": "andres.perez@clinica.com",
  "password": "Clave"
}

```

_Response body: 423 Error: Lock_

![Evidencia Caso 5](<HU-031/Caso 5/Captura de pantalla_26-11-2026_125023_127.0.0.1.jpeg>)

```

{
  "mensaje": "La cuenta se bloqueó temporalmente por 30 minutos",
  "data": null,
  "success": false
}

```

**CASO 6:**

_Request body:_

```

{
  "email": "sin.rol@clinica.com",
  "password": "Clave12345!"
}

```

_Response body: 403 Error: Forbidden_

![Evidencia Caso 6](<HU-031/Caso 6/Captura de pantalla_26-11-2026_125250_127.0.0.1.jpeg>)

```

{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}

```

**CASO 7:**

_Request body:_

**rol_requerido:** falla-externa

_Response body: 401 Error: Unathorized or 403 Error: Frobidden_

![Evidencia Caso 5](<HU-031/Caso 7/Captura de pantalla_26-11-2026_1322_127.0.0.1.jpeg>)

![Evidencia Caso 5](<HU-031/Caso 7/Captura de pantalla_26-11-2026_13229_127.0.0.1.jpeg>)

```

{
  "mensaje": "No cuenta con permisos para esta operación",
  "data": null,
  "success": false
}

```

```

{
  "mensaje": "Token de autenticación inválido o ausente",
  "data": null,
  "success": false
}

```

**CASO 8:**

_Request body:_

```

{
  "email": "falla-externa@clinica.com",
  "password": "Clave12345!"
}

```

_Response body: 503 Error: Service unavailable_

![Evidencia Caso 8](<HU-031/Caso 8/Captura de pantalla_26-11-2026_125516_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible validar las credenciales",
  "data": null,
  "success": false
}

```

---
