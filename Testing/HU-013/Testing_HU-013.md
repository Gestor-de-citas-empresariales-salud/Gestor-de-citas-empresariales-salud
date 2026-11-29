# GESTOR DE CITAS EMPRESARIALES SALUD

# TESTING: HU-013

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

### 2.1. HU-013: Controlar el límite de aforo de una sede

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

![Evidencia Caso 1](<Caso 1/Captura de pantalla_25-11-2026_11372_127.0.0.1.jpeg>)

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

![Evidencia Caso 2](<Caso 2/Captura de pantalla_25-11-2026_11425_127.0.0.1.jpeg>)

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

![Evidencia Caso 3](<Caso 3/Captura de pantalla_25-11-2026_114757_127.0.0.1.jpeg>)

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

![Evidencia Caso 4](<Caso 4/Captura de pantalla_25-11-2026_11495_127.0.0.1.jpeg>)

![Evidencia Caso 4](<Caso 4/Captura de pantalla_25-11-2026_114838_127.0.0.1.jpeg>)

![Evidencia Caso 4](<Caso 4/Captura de pantalla_25-11-2026_114922_127.0.0.1.jpeg>)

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

![Evidencia Caso 5](<Caso 5/Captura de pantalla_25-11-2026_115145_127.0.0.1.jpeg>)

![Evidencia Caso 5](<Caso 5/Captura de pantalla_25-11-2026_115215_127.0.0.1.jpeg>)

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

![Evidencia Caso 6](<Caso 6/Captura de pantalla_25-11-2026_11536_127.0.0.1.jpeg>)

```

{
  "mensaje": "No fue posible actualizar el aforo de la sede",
  "data": null,
  "success": false
}

```

---
