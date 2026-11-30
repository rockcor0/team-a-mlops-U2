# Pipeline de MLOps para Diagnóstico Clínico de Enfermedades Comunes y Huérfanas (Versión 2)

**Asignatura:** Electiva III — MLOps Engineering (Maestría en Inteligencia Artificial Aplicada)  

**Integrantes:**
- David Valencia – davidvalenciaj@gmail.com
- Alonso Arbeláez – alonsoarbelaez@gmail.com
- Ricardo Delgado – ridel007@gmail.com

---

Reestructuración de la propuesta de la semana 1, escrita para que un equipo de tecnología decida si la implementa. Cambios frente a la original: [`CHANGELOG.md`](CHANGELOG.md). Original: [`propuesta-v1/`](propuesta-v1/). Prototipo: código en [`servicio/`](servicio/) y documentación en [`docs/servicio-docker.md`](docs/servicio-docker.md).

---

## Resumen Ejecutivo (Decisión Go/No-Go)

| | |
| :--- | :--- |
| **Qué se propone** | Apoyo al diagnóstico para una red de unos 10 hospitales: clasifica el estado clínico y alerta sobre posibles enfermedades huérfanas, en la nube o sin conexión en el consultorio. El médico decide. |
| **Recomendación** | **Go condicionado:** piloto en 1 o 2 hospitales; extender solo si cumple los criterios de E0. |
| **Costo y equipo** | Alrededor de USD 500 al mes en AWS; 3 personas de ML y datos, y 1 o 2 médicos validadores. |
| **Condiciones** (si falta una, No-Go) | Convenios de datos con los hospitales, aprobación del comité de ética, concepto del INVIMA, médicos validadores con tiempo asignado y un primer modelo que cumpla E0 con datos históricos. |

| Riesgo | Mitigación |
| :--- | :--- |
| Pocos casos de enfermedades huérfanas. | Similitud con perfiles de Orphanet, que no requiere casos (E5). |
| Los diagnósticos confirmados llegan tarde. | *Drift* de datos y predicciones como alerta temprana (E10). |
| Peor desempeño en algún grupo de pacientes. | La equidad bloquea el paso a producción (E6). |
| Un modelo defectuoso llega a producción. | Aprobación médica y reversión inmediata (E7). |

---

## 1. Problema y Alcance

Estimar, a partir de síntomas y datos clínicos, si un paciente puede sufrir una enfermedad **común** (muchos datos) o **huérfana** (muy pocos). Decirle `NO ENFERMO` a un paciente enfermo es el error más costoso.

| Dimensión | Estimación | Consecuencia |
| :--- | :--- | :--- |
| Usuarios | Unos 10 hospitales y alrededor de 300 médicos, algunos rurales con conectividad intermitente. | Modo nube y modo local. |
| Enfermedades comunes | Entre 1 y 2 millones de consultas. | Caben en una máquina; sin procesamiento distribuido. |
| Enfermedades huérfanas | Decenas a cientos de casos por enfermedad; Orphanet aporta perfiles, no pacientes. | Se requieren técnicas para pocos datos. |
| Carga y latencia | Hasta unas 5.000 predicciones diarias, en menos de 1 s. | API REST con pocas réplicas; sin *streaming*. |

**Alcance:** datos estructurados (signos vitales, síntomas, laboratorio, edad, sexo), predicción en línea, monitoreo y reentrenamiento. **Fuera:** texto libre (NLP), imágenes, genómica y decisiones sin el médico.

---

## 2. Suposiciones Globales

| ID | Suposición | Implicación |
| :--- | :--- | :--- |
| **S1** | Es **apoyo al diagnóstico**; el médico decide. | Cada predicción se muestra con confianza y explicación, y se registra con su versión de modelo. |
| **S2** | Datos **tabulares y estructurados**. | Modelos de árboles; sin NLP ni GPU. |
| **S3** | **Equipo pequeño**: 3 personas y 1 o 2 médicos validadores. | Servicios gestionados y pocas herramientas. |
| **S4** | Datos **sensibles** (Ley 1581 de 2012); posible **dispositivo médico** ante el INVIMA. | Anonimización obligatoria y trazabilidad modelo–datos–predicciones. |
| **S5** | Las **etiquetas llegan tarde** (semanas o meses). | El monitoreo se apoya en *drift* y confianza. |
| **S6** | Se **puede usar nube** con datos seudonimizados. | Entrenamiento, registro y servicio en AWS. |
| **S7** | El **modo local** corre en un PC de unos 4 GB de RAM, sin GPU y con conexión intermitente. | Todo en CPU; el mismo modelo sirve en ambos modos. |

---

## 3. Diagrama General del Pipeline

Cada nodo indica la etapa (sección 4) y su tecnología. Las líneas punteadas son la sincronización del modo local.

```mermaid
flowchart LR
  subgraph H[Hospitales]
    HC[Historias clínicas] --> SEU[E2 Seudonimización HMAC<br/>k-anonimato]
  end
  EXT[SIVIGILA / Orphanet] --> LAND
  SEU --> LAND

  subgraph D[Datos · S3]
    LAND[E1 landing] --> VAL{E3 Validación<br/>Pandera}
    VAL -->|ok| CUR[curated]
    VAL -->|falla| QUA[quarantine]
    CUR --> FEAT[E4 Características<br/>DVC]
  end

  subgraph M[Desarrollo · SageMaker]
    FEAT --> TRAIN[E5 Entrenamiento<br/>LightGBM · similitud HPO · Isolation Forest]
    TRAIN --> GATE{E6 Quality gate<br/>Fairlearn · SHAP}
    GATE -->|aprobado por médico| REG[E7 Registro<br/>MLflow champion]
    GATE -->|rechazado| TRAIN
  end

  subgraph P[Despliegue]
    GIT[E8 GitHub Actions] --> ECR[ECR]
    ECR --> NUBE[E9 Nube<br/>ECS Fargate + ALB]
    ECR --> LOCAL[E9 Local<br/>Docker]
    REG --> NUBE
    REG -.-> LOCAL
  end

  MED((Médico)) <--> NUBE
  MED <--> LOCAL
  NUBE --> MON[E10 Monitoreo<br/>Evidently · CloudWatch]
  LOCAL -.sincroniza.-> MON
  MON -->|alerta| RE[E11 Reentrenamiento]
  CUR -->|diagnósticos confirmados| RE
  RE --> TRAIN
```

La orquestación (T1) coordina los flujos batch; la inferencia es en línea y no pasa por ella.

---

## 4. Etapas del Pipeline

Cada etapa indica su objetivo, proceso, suposiciones y decisiones tecnológicas con lo descartado.

### Fase de Diseño

#### E0. Requisitos y criterios de éxito

Criterios fijados antes de entrenar, en `config/criterios.yaml` (versionado; los cambios los aprueba un médico). Los usan E6 y E10.

| Criterio | Umbral inicial |
| :--- | :--- |
| Recall de `AGUDA`, `CRÓNICA` y `TERMINAL` | Al menos 0,90 por estado |
| F1 macro de los 5 estados | Al menos 0,75 |
| Recall / precisión de la alerta huérfana | Al menos 0,80 / al menos 0,20 |
| Error de calibración (ECE) | Como máximo 0,05 |
| Diferencia de Recall entre subgrupos | Como máximo 5 puntos porcentuales |
| Latencia p95 | Menos de 1 s en nube y de 2 s en local |
| Disponibilidad en nube | Al menos 99,5 % mensual |

- **Suposición E0-a:** son umbrales de diseño, no validados clínicamente; se revisan tras el primer entrenamiento.
- **Decisión:** no usar *accuracy*, porque con este desbalance un modelo que ignora las huérfanas supera el 99 %.

### Fase de Datos

#### E1. Ingesta de datos

**Proceso.** Un contenedor en cada hospital extrae cada día la historia clínica y el laboratorio (HL7 FHIR o CSV), seudonimiza (E2), convierte a Parquet y sube a la zona `landing` de S3, cifrado con KMS. SIVIGILA (trimestral) y Orphadata con la ontología HPO (semestral) entran por un flujo aparte (T1).

- **E1-a:** cada hospital permite instalar el contenedor con lectura de su historia clínica. *Si no*, envía un CSV seudonimizado por SFTP.
- **E1-b:** SIVIGILA requiere convenio con el INS. *Sin él*, las huérfanas dependen de la red y Orphanet.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Batch diario | 5.000 consultas al día no requieren tiempo real. | Kafka, Kinesis. |
| Contenedor Python (pandas) | Igual en todo hospital; el equipo lo domina. | Airbyte: otro servidor. |
| S3 (`landing`, `curated`, `quarantine`) en Parquet | Barato, cifrado y auditable. | RDS, Redshift: costo fijo. |
| Sin procesamiento distribuido | Los datos caben en memoria. | Spark / EMR. |

#### E2. Anonimización y gobierno de datos

**Proceso.** En el hospital se eliminan los identificadores directos y el del paciente se reemplaza por un **seudónimo HMAC-SHA256** con una llave que solo guarda el hospital; así se unen consultas y confirmaciones (E11) sin conocer la identidad. Se generalizan municipio y fechas, y se verifica **k-anonimato (k = 5)** antes de enviar. En la nube: mínimo privilegio, auditoría y retención automática.

- **E2-a:** existe base legal (autorización o comité de ética). Es prerrequisito, no tarea del pipeline.
- **E2-b:** en huérfanas el riesgo de re-identificación es alto. *Implicación:* generalización más agresiva.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| HMAC en lugar de borrar el identificador | Permite el reentrenamiento sin re-identificar. | Borrarlo. |
| Python y pycanon | Reglas explícitas y probadas con pytest. | Presidio: para texto libre. |
| IAM, CloudTrail y ciclo de vida de S3 | Incluidos en AWS. | Lake Formation: innecesario. |

#### E3. Validación y calidad de datos

**Proceso.** Cada lote se valida contra un esquema de tipos y rangos (por ejemplo, temperatura de 30 a 45 °C). Lo inválido va a `quarantine` con su motivo; lo válido, a `curated`. Si se rechaza más del 5 % del lote, se retiene completo y se avisa: suele ser un cambio en el sistema de origen.

- **E3-a:** los rangos los definen los médicos y admiten todo valor fisiológicamente posible.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Pandera | Esquemas en Python, sin servidor. | Great Expectations: excesivo para 20 variables. |
| El mismo esquema valida las peticiones al servicio (E9) | El modelo nunca recibe lo que rechazaría en entrenamiento. | Validar solo en entrenamiento. |

#### E4. Ingeniería de características y versionamiento

**Proceso.** Un **paquete de Python** compartido calcula las variables igual en entrenamiento y en el servicio, y codifica los síntomas con la ontología **HPO**, el lenguaje de Orphanet. **DVC** versiona cada conjunto en S3 y lo vincula al commit y al modelo.

- **E4-a:** el médico aporta todas las variables en la consulta. *Implicación:* no se necesita almacén de características en línea.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Paquete compartido (pandas, scikit-learn) | Evita el *training-serving skew* sin otro servicio. | Feature Store: para varios equipos y acceso en línea. |
| DVC sobre S3 | Responde con qué datos se entrenó cada modelo (S4). | Versionado de S3 solo. |

### Fase de Desarrollo

#### E5. Entrenamiento y experimentación

**Modelo:** tres componentes en un solo artefacto.

| Componente | Técnica |
| :--- | :--- |
| Clasificador de los 5 estados | LightGBM con pesos por clase y calibración isotónica. |
| Buscador de enfermedades huérfanas | Similitud del coseno entre los síntomas HPO del paciente y cerca de 6.000 perfiles de Orphanet; no necesita casos. |
| Detector de atípicos | Isolation Forest. |

La alerta huérfana se activa por alta similitud, o por paciente atípico con baja confianza, y sugiere las 3 enfermedades más parecidas.

**Proceso.** Prueba con los últimos 3 meses y sin mezclar pacientes entre conjuntos; 50 intentos de búsqueda bayesiana de hiperparámetros; calibración y ajuste de umbrales; registro de cada experimento (E7).

**Dónde y con qué.** Exploración en **SageMaker Studio**, sin sacar los datos. Entrenamiento como **SageMaker Training Job** en `ml.m5.4xlarge` (16 vCPU, 64 GB, sin GPU) con capacidad *spot*: de 2 a 4 horas por ejecución.

- **E5-a:** los perfiles de Orphanet reflejan a la población local. *Si no*, los casos confirmados (E11) lo revelan.
- **E5-b:** las métricas huérfanas tienen alta varianza. *Implicación:* el *quality gate* usa el límite inferior del intervalo de confianza.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| LightGBM | Rápido en CPU, maneja nulos y es compatible con SHAP. | XGBoost: más lento. Redes neuronales: menos explicables. |
| Similitud HPO | Conocimiento médico curado, en milisegundos y explicable. | Redes prototípicas: GPU y más casos. |
| Pesos por clase | Sin datos falsos. | SMOTE: pacientes imposibles. |
| Optuna y scikit-learn | Estándar, sin servidor. | SageMaker Automatic Model Tuning: costo extra. |
| Training Jobs *spot* | Se paga solo al entrenar. | EC2 permanente; GPU. |

#### E6. Evaluación y *quality gate*

**Proceso.** El candidato (*challenger*) se rechaza si incumple E0, si la diferencia de Recall entre sexo, edad, zona u hospital supera E0, o si empeora en más de 1 punto el Recall de un estado crítico frente al modelo en producción (*champion*). Se generan explicaciones SHAP, y un médico validador aprueba o rechaza.

- **E6-a:** la revisión médica toma hasta una semana. En salud, la seguridad pesa más que la velocidad.
- **E6-b:** los subgrupos con menos de 30 casos se reportan sin bloquear.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Fairlearn | Mide cualquier métrica por subgrupo. | Cálculo manual. |
| SHAP | Exacto en árboles; el médico ve la misma explicación. | LIME: inestable. |

#### E7. Registro de modelos

**Proceso.** Cada versión guarda el artefacto, el *hash* de los datos, el commit, el reporte y la aprobación médica. Al aprobarse, el alias `champion` pasa a la nueva versión y la previa queda como `anterior`; se escribe `champion.json` en S3 con la ruta del modelo. **El servicio lee ese archivo, no MLflow.** Para revertir basta con mover el alias y el archivo.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| MLflow gestionado en SageMaker, encendido solo en horario laboral | Abierto y sin servidor propio; apagarlo reduce su costo a un tercio. | MLflow en EC2: mantenimiento. Weights & Biases: datos fuera de AWS. |

### Fase de Despliegue

#### E8. CI/CD

**Proceso.** En cada *pull request*: *ruff*, pytest, una prueba de integración con un modelo pequeño y datos sintéticos, y `terraform plan`, más la aprobación de otro integrante. Al integrar a `main`: imágenes a ECR, despliegue en *staging* con pruebas de humo y, tras **aprobación manual**, despliegue gradual en producción con reversión automática. El modelo no viaja en la imagen: un modelo nuevo no exige reconstruirla.

- **E8-a:** *staging* usa solo datos sintéticos.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| GitHub Actions | Ya se usa en el prototipo. | Jenkins: otro servidor. |
| Terraform | Infraestructura revisable y reproducible. | Consola manual. |
| OIDC con AWS | Credenciales temporales. | Llaves de larga duración. |

#### E9. Despliegue y consumo del modelo

Una **única imagen Docker** con la API en Flask (evolución del prototipo) sirve en dos modos. Al arrancar carga el modelo que indica `champion.json`.

| | **Nube (por defecto)** | **Local** |
| :--- | :--- | :--- |
| Dónde | AWS São Paulo: ECS Fargate, de 2 a 4 tareas de 1 vCPU y 2 GB, con balanceador HTTPS. | PC del consultorio con Docker, instalado por TI del hospital. |
| Acceso | Médicos con Cognito; sistemas con OAuth; WAF. | Solo `localhost`. |
| Modelo nuevo | Redespliegue de ECS sin cortar el servicio. | Revisa una vez al día y descarga por la API de la nube con el usuario del médico; sin conexión, usa el último. |
| Predicciones | CloudWatch Logs, luego S3 (E10). | Archivo local, subido por la API al volver la conexión. |

**Respuesta de `POST /predecir`:** estado clínico con sus probabilidades, confianza, alerta huérfana con las 3 enfermedades más parecidas, los 3 factores SHAP principales y la versión del modelo. Contrato documentado en OpenAPI.

- **E9-a:** la petición solo trae el seudónimo del paciente. En modo local lo calcula el contenedor con la llave del hospital, así que el identificador no sale del consultorio.
- **E9-b:** un consultorio puede pasar días sin conexión. *Implicación:* la interfaz avisa si el modelo tiene más de 30 días.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Flask con Gunicorn | Continuidad con el prototipo; suficiente para esta carga. | FastAPI: reescribir sin ganancia. |
| ECS Fargate | Contenedores sin servidores. | EKS: sobredimensionado. Lambda: arranques en frío. |
| Docker en local | Misma imagen; Podman si la licencia no aplica. | Instalar Python en cada PC. |

### Fase de Monitoreo y Mejora Continua

#### E10. Monitoreo

| Capa | Señales | Acción |
| :--- | :--- | :--- |
| Servicio (tiempo real) | Latencia, errores, disponibilidad. | Latencia p95 mayor a 1 s o errores por encima del 1 % → alerta. |
| Entradas (tiempo real) | Rechazos del esquema por hospital. | Por encima del 5 % → revisar el hospital. |
| *Drift* (diario) | Kolmogorov-Smirnov y Wasserstein (numéricas), Jensen-Shannon (categóricas), distribución de predicciones y confianza. | *Drift* en al menos el 30 % de las variables o en una crítica → evaluar reentrenamiento. |
| Desempeño y equidad (mensual) | Recall por estado y subgrupo con diagnósticos confirmados. | Por debajo de E0 → revertir y reentrenar. |

***Concept drift*:** el **súbito** (brote epidémico) se ve como un salto diario; el **gradual o incremental** (envejecimiento de la población), como una tendencia semanal; el **recurrente** (temporada de dengue) se compara con la misma temporada del año anterior para no reentrenar en vano.

**Causa raíz:** ante una alerta se descarta primero la infraestructura, luego un hospital puntual y por último el modelo. **Dashboards:** CloudWatch para el equipo técnico, reportes de Evidently para ML y un reporte mensual de equidad para los médicos.

- **E10-a:** los umbrales de alerta se ajustan en los primeros meses para evitar falsas alarmas.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Evidently AI | Implementa KS, Wasserstein y Jensen-Shannon, sin servidor. | SageMaker Model Monitor: para endpoints. Arize: datos fuera de AWS. |
| CloudWatch y SNS | Ya integrados con ECS. | Prometheus y Grafana: hay que operarlos. |

#### E11. Retroalimentación y reentrenamiento

**Proceso.** El diagnóstico confirmado (CIE-10) llega en los lotes del hospital y se une a la predicción por el seudónimo. Se reentrena con **todos** los datos cuando ocurre lo primero de: un mes transcurrido, *drift* atribuido al modelo, 5.000 confirmaciones nuevas o 10 casos huérfanos, o desempeño bajo E0. El candidato pasa por E6.

- **E11-a:** la opinión del médico ("de acuerdo" o "en desacuerdo") está sesgada. *Implicación:* sirve para monitorear, **no como etiqueta**.
- **E11-b:** si los médicos confían en el modelo, sus diagnósticos se le parecen. *Implicación:* se audita mensualmente una muestra aleatoria.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Reentrenar por disparadores | Cada modelo se evalúa y aprueba. | Aprendizaje en línea: sin control (S1). |
| Etiquetas desde la historia clínica | Ya existen. | Label Studio. |

### Proceso Transversal

#### T1. Orquestación

| Flujo | Disparador | Pasos |
| :--- | :--- | :--- |
| F1. Validación | Archivo en `landing`. | Validar → `curated` / `quarantine` (E3). |
| F2. Monitoreo | Diario a las 6:00. | *Drift* y calidad → alertas (E10). |
| F3. Reentrenamiento | Disparadores de E11. | Entrenar → evaluar → **aprobación médica** → `champion` (E5–E7). |
| F4. Fuentes externas | Trimestral y semestral. | Descargar → validar (E1). |

EventBridge dispara; Step Functions encadena, reintenta hasta 3 veces y avisa por SNS. En F3 envía al médico un correo con enlaces para aprobar o rechazar, y espera su respuesta. Los procesos batch corren en Fargate y el entrenamiento en SageMaker.

- **T1-a:** son 4 flujos que cambian poco.

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| EventBridge y Step Functions | Sin servidor, con reintentos y espera de aprobación, por pocos dólares al mes. | Airflow / MWAA: cientos de dólares fijos al mes; excesivo para 4 flujos. |
| Fargate para batch | Sin límite de duración. | Lambda: máximo 15 minutos. |

---

## 5. Infraestructura Cloud y Costos

Todo en **AWS `sa-east-1` (São Paulo)**, definido con Terraform y replicado a menor escala en *staging*. Tres imágenes en ECR: `servicio` (Fargate y local), `batch` (F1, F2, F4) y `entrenamiento` (SageMaker).

| Componente | Tamaño | USD / mes (aproximado) |
| :--- | :--- | ---: |
| Servicio (Fargate) | 2 tareas, 24/7 | 100 |
| *Staging* | 1 tarea en horario laboral | 20 |
| Balanceadores | Producción y *staging* | 50 |
| NAT Gateway | 1 | 50 |
| WAF y Cognito | Unos 300 médicos | 15 |
| Training Jobs *spot* | 1 a 3 ejecuciones | 20 |
| SageMaker Studio | 3 personas | 40 |
| MLflow gestionado | Horario laboral | 150 |
| S3, CloudWatch, Step Functions y otros | | 50 |
| **Total** | | **Alrededor de 500** |

Son órdenes de magnitud por confirmar con la AWS Pricing Calculator. Con MLflow encendido 24/7, el total sube a unos USD 800. El modo local no tiene costo de nube.

---

## 6. Prototipo Implementado

[`docs/servicio-docker.md`](docs/servicio-docker.md) documenta el punto de partida de E9: servicio Flask en Docker con los 5 estados, validación de entradas, registro de predicciones, pruebas con pytest y CI/CD con GitHub Actions. Todavía es propuesta: el modelo entrenado (hoy son reglas), la infraestructura en AWS, el monitoreo y el reentrenamiento.
