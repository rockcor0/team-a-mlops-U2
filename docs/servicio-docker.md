# Servicio Clínico en Docker (Prototipo Implementado)

Este documento describe el servicio contenerizado que implementa el modo de uso **local** del pipeline propuesto en el [README](../README.md). El modelo es simulado con reglas clínicas: no se entrena ningún modelo de ML. El código, el `Dockerfile` y las pruebas están en la carpeta [`servicio/`](../servicio/).

| Anexo | Contenido |
| :--- | :--- |
| [`instrucciones-docker.md`](instrucciones-docker.md) | Construir, correr y detener la imagen; usar la imagen publicada; correr las pruebas. |
| [`ejemplos-api.md`](ejemplos-api.md) | Peticiones de ejemplo para cada uno de los 5 estados y respuesta de `/estadisticas`. |

---

## 1. Finalidad del Servicio

Empaqueta un servicio web y API REST en **Python + Flask** dentro de una imagen de Docker para que cualquier médico pueda desplegar el modelo en su propio computador y obtener diagnósticos sin instalar dependencias locales. El modelo puede evaluar síntomas de pacientes tanto para **enfermedades comunes** (abundancia de datos) como para **enfermedades huérfanas** (escasez de datos).

---

## 2. Descripción de la Función del Modelo (`model.py`)

La función `predecir_estado_paciente` recibe **mínimo 3 parámetros clínicos** (y un 4.º parámetro opcional de apoyo) y evalúa el cuadro del paciente para retornar exactamente alguno de los **5 estados exigidos**:

- `NO ENFERMO`
- `ENFERMEDAD LEVE`
- `ENFERMEDAD AGUDA`
- `ENFERMEDAD CRÓNICA`
- `ENFERMEDAD TERMINAL`

### Parámetros de entrada

| Parámetro | Tipo | Descripción Clínica |
| :--- | :--- | :--- |
| `temperatura` | `float` | Temperatura corporal en grados Celsius (°C). Normal: $\le 37.2^\circ\text{C}$. Fiebre alta: $\ge 38.5^\circ\text{C}$. |
| `duracion_dias` | `int` | Días de evolución de los síntomas. Cuadros $\ge 30$ días (o $\ge 14$ días con biomarcador alterado) indican cronicidad. |
| `severidad_dolor` | `int` | Escala subjetiva de dolor/malestar de `0` (sin dolor) a `10` (dolor severo $\ge 7$). |
| `biomarcador_anormal` | `int` *(opcional)* | `0` = Normal (valor por defecto), `1` = Alteración en laboratorio o signo de alarma clínica. |

**Enfermedad terminal:** se predice cuando coinciden una evolución de $\ge 60$ días, dolor muy severo ($\ge 9$) y biomarcador alterado (`1`). Esta regla se evalúa antes que la de enfermedad crónica.

---

## 3. Construir y Correr la Imagen de Docker

```bash
cd servicio
docker build -t servicio-medico-ml:1.0 .
docker run -d -p 5000:5000 --name contenedor-medico servicio-medico-ml:1.0
```

El paso a paso completo (prerrequisitos, verificación, volumen para conservar estadísticas, imagen publicada y cómo detener el contenedor) está en el anexo [`instrucciones-docker.md`](instrucciones-docker.md).

---

## 4. Cómo Obtener Respuestas del Modelo

| Forma | Uso | Ejemplo |
| :--- | :--- | :--- |
| **Navegador web** | Abrir `http://localhost:5000`, ingresar los valores (o pulsar uno de los 5 botones de casos de prueba) y hacer clic en **"Evaluar Estado del Paciente"**. | — |
| **`POST /predecir`** | Enviar los parámetros en JSON, con nombre o como lista en `valores`. | `curl -X POST http://localhost:5000/predecir -H "Content-Type: application/json" -d '{"temperatura": 39.1, "duracion_dias": 4, "severidad_dolor": 8, "biomarcador_anormal": 1}'` |
| **`GET /predecir`** | Enviar los parámetros en la URL, desde el navegador o `curl`. | `http://localhost:5000/predecir?temperatura=39.1&duracion_dias=4&severidad_dolor=8` |

La respuesta incluye el `estado`, su `justificacion` y los `parametros_recibidos`. El anexo [`ejemplos-api.md`](ejemplos-api.md) tiene una petición por cada uno de los 5 estados.

---

## 5. Reporte de Estadísticas de las Predicciones (`GET /estadisticas`)

Cada predicción realizada (desde la interfaz web o desde `/predecir`) se exporta como una línea JSON en el archivo `/app/data/predicciones.jsonl` del contenedor (configurable con la variable de entorno `RUTA_ESTADISTICAS`). Las peticiones con datos inválidos no se registran. El reporte se consulta en `http://localhost:5000/estadisticas` (también hay un enlace en la interfaz web):

| Campo | Descripción |
| :--- | :--- |
| `total_predicciones` | Número total de predicciones registradas. |
| `predicciones_por_categoria` | Número total de predicciones por cada una de las 5 categorías. |
| `ultimas_predicciones` | Últimas 5 predicciones realizadas, de la más reciente a la más antigua. |
| `fecha_ultima_prediccion` | Fecha y hora de la última predicción (`null` si aún no hay predicciones). |

Un ejemplo de respuesta está en [`ejemplos-api.md`](ejemplos-api.md#get-estadisticas).

---

## 6. Pruebas Unitarias

Las pruebas unitarias (`servicio/tests/test_modelo.py`) usan **pytest** y verifican que:

1. Distintos grupos de parámetros de entrada producen las **5 categorías** del modelo.
2. Antes de cualquier predicción, `GET /estadisticas` retorna los **valores por defecto** (conteos en 0, sin predicciones y sin fecha).
3. Después de una predicción, la **última predicción** de las estadísticas es la esperada.

Cada prueba usa su propio archivo de estadísticas temporal, por lo que no modifican los datos reales. Cómo correrlas localmente: [`instrucciones-docker.md`](instrucciones-docker.md#correr-las-pruebas-unitarias-sin-docker).

---

## 7. Pipeline de CI/CD con GitHub Actions

El pipeline está definido en `.github/workflows/workflow.yaml`. La rama `main` está protegida, por lo que los cambios solo ingresan mediante pull requests.

| Evento | Tareas |
| :--- | :--- |
| **Pull request contra `main`** | 1. Comenta en el PR: *"CI/CD en acción. Ejecutando tareas …"*.<br>2. Corre las pruebas unitarias.<br>3. Si pasan, comenta en el PR: *"CI/CD terminado con éxito."*. |
| **Commit en `main`** (merge de un PR) | 1. Vuelve a correr las pruebas unitarias.<br>2. Si pasan, construye la imagen de Docker y la publica en GitHub Packages (`ghcr.io/rockcor0/team-a-mlops-u2`). |

Cómo descargar y correr la imagen publicada: [`instrucciones-docker.md`](instrucciones-docker.md#alternativa-usar-la-imagen-publicada).
