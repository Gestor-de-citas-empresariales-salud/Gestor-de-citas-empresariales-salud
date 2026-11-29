# GESTOR DE CITAS EMPRESARIALES SALUD

# TESTING: HU-014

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

---

## 2. TESTING

### 2.1. HU-014: Generar los espacios de la agenda médica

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

![Evidencia Caso 1](<Caso 1/Captura de pantalla_25-11-2026_12818_127.0.0.1.jpeg>)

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

![Evidencia Caso 2](<Caso 2/Captura de pantalla_25-11-2026_12916_127.0.0.1.jpeg>)

![Evidencia Caso 2](<Caso 2/Captura de pantalla_25-11-2026_12959_127.0.0.1.jpeg>)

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

![Evidencia Caso 3](<Caso 3/Captura de pantalla_25-11-2026_121354_127.0.0.1.jpeg>)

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

![Evidencia Caso 4](<Caso 4/Captura de pantalla_25-11-2026_121525_127.0.0.1.jpeg>)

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

![Evidencia Caso 5](<Caso 5/Captura de pantalla_25-11-2026_1203_127.0.0.1.jpeg>)

![Evidencia Caso 5](<Caso 5/Captura de pantalla_25-11-2026_12032_127.0.0.1.jpeg>)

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

![Evidencia Caso 6](<Caso 6/Captura de pantalla_25-11-2026_115840_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible generar la agenda",
  "data": null,
  "success": false
}

```

---
