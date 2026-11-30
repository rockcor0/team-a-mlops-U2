# Anexo: Ejemplos de Uso de la API

Peticiones de ejemplo para obtener cada uno de los 5 estados del servicio descrito en [`servicio-docker.md`](servicio-docker.md), con el contenedor corriendo en `http://localhost:5000`.

## `POST /predecir` (JSON)

Se pueden enviar los parámetros como un diccionario JSON o como una lista de valores.

### 1. Obtener estado `NO ENFERMO`
```bash
curl -X POST http://localhost:5000/predecir \
  -H "Content-Type: application/json" \
  -d '{"temperatura": 36.6, "duracion_dias": 1, "severidad_dolor": 1, "biomarcador_anormal": 0}'
```
**Respuesta esperada:**
```json
{
  "estado": "NO ENFERMO",
  "justificacion": "Signos vitales dentro de rangos normales, sin dolor significativo ni alteraciones en biomarcadores.",
  "parametros_recibidos": {
    "biomarcador_anormal": 0,
    "duracion_dias": 1,
    "severidad_dolor": 1,
    "temperatura": 36.6
  }
}
```

### 2. Obtener estado `ENFERMEDAD LEVE`
```bash
curl -X POST http://localhost:5000/predecir \
  -H "Content-Type: application/json" \
  -d '{"temperatura": 37.6, "duracion_dias": 3, "severidad_dolor": 4, "biomarcador_anormal": 0}'
```
**Respuesta esperada:** `"estado": "ENFERMEDAD LEVE"`

### 3. Obtener estado `ENFERMEDAD AGUDA`
```bash
curl -X POST http://localhost:5000/predecir \
  -H "Content-Type: application/json" \
  -d '{"temperatura": 39.1, "duracion_dias": 4, "severidad_dolor": 8, "biomarcador_anormal": 1}'
```
**Respuesta esperada:** `"estado": "ENFERMEDAD AGUDA"`

### 4. Obtener estado `ENFERMEDAD CRÓNICA`
```bash
curl -X POST http://localhost:5000/predecir \
  -H "Content-Type: application/json" \
  -d '{"temperatura": 37.4, "duracion_dias": 45, "severidad_dolor": 5, "biomarcador_anormal": 1}'
```
**Respuesta esperada:** `"estado": "ENFERMEDAD CRÓNICA"`

### 5. Obtener estado `ENFERMEDAD TERMINAL`
```bash
curl -X POST http://localhost:5000/predecir \
  -H "Content-Type: application/json" \
  -d '{"temperatura": 37.0, "duracion_dias": 120, "severidad_dolor": 9, "biomarcador_anormal": 1}'
```
**Respuesta esperada:** `"estado": "ENFERMEDAD TERMINAL"`

### Envío alternativo como lista de 3 valores
```bash
curl -X POST http://localhost:5000/predecir \
  -H "Content-Type: application/json" \
  -d '{"valores": [39.0, 2, 8]}'
```

## `GET /predecir` (directo en la URL o el navegador)

- **NO ENFERMO:**  
  `http://localhost:5000/predecir?temperatura=36.6&duracion_dias=1&severidad_dolor=1`
- **ENFERMEDAD LEVE:**  
  `http://localhost:5000/predecir?temperatura=37.6&duracion_dias=3&severidad_dolor=4`
- **ENFERMEDAD AGUDA:**  
  `http://localhost:5000/predecir?temperatura=39.1&duracion_dias=4&severidad_dolor=8`
- **ENFERMEDAD CRÓNICA:**  
  `http://localhost:5000/predecir?temperatura=37.4&duracion_dias=45&severidad_dolor=5`
- **ENFERMEDAD TERMINAL:**  
  `http://localhost:5000/predecir?temperatura=37.0&duracion_dias=120&severidad_dolor=9&biomarcador_anormal=1`

## `GET /estadisticas`

```bash
curl http://localhost:5000/estadisticas
```

**Respuesta esperada:**
```json
{
  "fecha_ultima_prediccion": "2026-11-19T20:14:38-05:00",
  "predicciones_por_categoria": {
    "ENFERMEDAD AGUDA": 1,
    "ENFERMEDAD CRÓNICA": 0,
    "ENFERMEDAD LEVE": 0,
    "ENFERMEDAD TERMINAL": 1,
    "NO ENFERMO": 0
  },
  "total_predicciones": 2,
  "ultimas_predicciones": [
    {
      "estado": "ENFERMEDAD TERMINAL",
      "fecha": "2026-11-19T20:14:38-05:00",
      "parametros": {"biomarcador_anormal": 1, "duracion_dias": 120, "severidad_dolor": 9, "temperatura": 37.0}
    },
    {
      "estado": "ENFERMEDAD AGUDA",
      "fecha": "2026-11-19T20:14:38-05:00",
      "parametros": {"biomarcador_anormal": 1, "duracion_dias": 4, "severidad_dolor": 8, "temperatura": 39.1}
    }
  ]
}
```
