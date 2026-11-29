# GESTOR DE CITAS EMPRESARIALES SALUD

# TESTING: HU-018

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

### 2.1. HU-018: Agendar una cita médica

**CASO 1:**

_Request body:_

```

{
    "paciente_id": "b3c1f1de-5a1e-4f0b-9d3a-2f7b1c9e8a10",
    "espacio_id": "efb29033-3f4d-4118-8e49-7cd3bd328cad"
}

```

_Response body: 201_

![Evidencia Caso 1](<Caso 1/Captura de pantalla_25-11-2026_124157_127.0.0.1.jpeg>)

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

![Evidencia Caso 2](<Caso 2/Captura de pantalla_25-11-2026_12433_127.0.0.1.jpeg>)

![Evidencia Caso 2](<Caso 2/Captura de pantalla_25-11-2026_124242_127.0.0.1.jpeg>)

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

![Evidencia Caso 3](<Caso 3/Captura de pantalla_25-11-2026_124718_127.0.0.1.jpeg>)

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

![Evidencia Caso 4](<Captura de pantalla_25-11-2026_125052_127.0.0.1.jpeg>)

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

![Evidencia Caso 5](<Caso 5/Captura de pantalla_25-11-2026_12552_127.0.0.1.jpeg>)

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

![Evidencia Caso 6](<Caso 6/Captura de pantalla_25-11-2026_12399_127.0.0.1.jpeg>)

![Evidencia Caso 6](<Caso 6/Captura de pantalla_25-11-2026_123953_127.0.0.1.jpeg>)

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

![Evidencia Caso 7](<Caso 7/Captura de pantalla_25-11-2026_123659_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible agendar la cita",
  "data": null,
  "success": false
}

```

---
