# GESTOR DE CITAS EMPRESARIALES SALUD

# TESTING: HU-031

---

## 1. DATOS INICIALES PARA EL TESTING

### 1.1. Base de datos en memoria inicial para profesionales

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

### 2.1. HU-031: Autenticarse y validar permisos por rol

**CASO 1:**

_Request body:_

```

{
  "email": "andres.perez@clinica.com",
  "password": "Clave12345!"
}

```

_Response body: 200_

![Evidencia Caso 1](<Caso 1/Captura de pantalla_26-11-2026_122435_127.0.0.1.jpeg>)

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

![Evidencia Caso 2](<Caso 2/Captura de pantalla_29-11-2026_162528_127.0.0.1.jpeg>)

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

![Evidencia Caso 3](<Caso 3/Captura de pantalla_26-11-2026_12321_127.0.0.1.jpeg>)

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

![Evidencia Caso 4](<Caso 4/Captura de pantalla_26-11-2026_124939_127.0.0.1.jpeg>)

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

![Evidencia Caso 5](<Caso 5/Captura de pantalla_26-11-2026_125023_127.0.0.1.jpeg>)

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

![Evidencia Caso 6](<Caso 6/Captura de pantalla_26-11-2026_125250_127.0.0.1.jpeg>)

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

![Evidencia Caso 5](<Caso 7/Captura de pantalla_26-11-2026_1322_127.0.0.1.jpeg>)

![Evidencia Caso 5](<Caso 7/Captura de pantalla_26-11-2026_13229_127.0.0.1.jpeg>)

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

![Evidencia Caso 8](<Caso 8/Captura de pantalla_26-11-2026_125516_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible validar las credenciales",
  "data": null,
  "success": false
}

```

---
