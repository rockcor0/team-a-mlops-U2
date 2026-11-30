# Pipeline de MLOps para Diagnóstico Clínico de Enfermedades Comunes y Huérfanas (Versión 2)

**Asignatura:** Electiva III — MLOps Engineering (Maestría en Inteligencia Artificial Aplicada)  

**Integrantes:**
- David Valencia – davidvalenciaj@gmail.com
- Alonso Arbeláez – alonsoarbelaez@gmail.com
- Ricardo Delgado – ridel007@gmail.com

---

Reestructuración de la propuesta de pipeline de MLOps de la semana 1, escrita para que un equipo de tecnología decida si la implementa.

| Documento | Contenido |
| :--- | :--- |
| Este `README.md` | Propuesta del pipeline (versión 2): suposiciones, etapas, tecnologías justificadas, infraestructura, costos y diagrama general. |
| [`CHANGELOG.md`](CHANGELOG.md) | Cambios entre la propuesta original y la versión 2. |
| [`propuesta-v1/`](propuesta-v1/) | Propuesta original de la semana 1, sin modificaciones. |
| [`docs/servicio-docker.md`](docs/servicio-docker.md) | Prototipo implementado: servicio clínico en Docker con CI/CD. |

---

## Resumen Ejecutivo (Decisión Go/No-Go)

| | |
| :--- | :--- |
| **Qué se propone** | Un sistema de apoyo al diagnóstico para una red de unos 10 hospitales. Clasifica el estado clínico del paciente y alerta sobre posibles enfermedades huérfanas, desde la nube o desde el computador del consultorio cuando no hay conexión. El médico siempre toma la decisión final. |
| **Recomendación** | **Go condicionado:** empezar con un piloto en 1 o 2 hospitales y extenderlo a toda la red solo si el piloto cumple los criterios de éxito (E0). |
| **Costo y equipo** | Alrededor de USD 500 al mes en AWS (sección 5). 3 personas de ML y datos, con el apoyo de 1 o 2 médicos validadores. Sin GPU ni componentes con costo fijo alto. |
| **Condiciones para el Go** (si falta una, la decisión es No-Go) | Convenios de uso de datos firmados con los hospitales. Aprobación del comité de ética. Concepto del INVIMA sobre si el sistema es un dispositivo médico. Médicos validadores con tiempo asignado. Un primer modelo que cumpla los criterios de E0 con datos históricos. |

| Riesgo principal | Mitigación |
| :--- | :--- |
| Muy pocos casos de enfermedades huérfanas para entrenar. | Similitud con los perfiles de síntomas de Orphanet, que no requiere casos (E5). |
| Los diagnósticos confirmados llegan semanas o meses después. | Monitoreo del *drift* de datos y de predicciones como alerta temprana (E10). |
| El modelo funciona peor para algún grupo de pacientes. | La equidad entre subgrupos bloquea el paso a producción (E6). |
| Un modelo defectuoso llega a producción. | Aprobación médica antes de cada cambio y reversión inmediata a la versión anterior (E7). |

---

## 1. Problema y Alcance

### 1.1 Problema

Se requiere un modelo que, a partir de los síntomas y datos clínicos de un paciente, estime si puede sufrir alguna enfermedad, tanto **comunes** (muchos datos) como **huérfanas** (muy pocos). El reto es sostenerlo en producción: los casos raros crecen lentamente, las etiquetas confirmadas llegan tarde y decirle `NO ENFERMO` a un paciente enfermo tiene un costo clínico alto.

### 1.2 Problema cuantificado

Estimaciones de diseño (ver [Suposiciones Globales](#2-suposiciones-globales)) que definen qué tecnologías se justifican y cuáles serían sobreingeniería.

| Dimensión | Valor estimado | Consecuencia para el diseño |
| :--- | :--- | :--- |
| **Usuarios** | Red de unos 10 hospitales / IPS en Colombia y alrededor de 300 médicos, incluidos consultorios rurales con conectividad intermitente. | Dos modos de uso: nube y ejecución local en el consultorio. |
| **Datos de enfermedades comunes** | Entre 1 y 2 millones de consultas anonimizadas. | Caben en una sola máquina; no se requiere procesamiento distribuido. |
| **Datos de enfermedades huérfanas** | Decenas a cientos de casos confirmados por enfermedad (red y SIVIGILA). Orphanet aporta perfiles de síntomas, no pacientes. | Un clasificador supervisado no basta; se requieren técnicas para pocos datos. |
| **Carga en producción** | Hasta unas 5.000 predicciones diarias. | Un servicio con pocas réplicas es suficiente. |
| **Latencia** | Menos de 1 segundo por paciente, durante la consulta. | Inferencia en línea por API REST; no se requiere *streaming*. |

### 1.3 Alcance

| Dentro del alcance | Fuera del alcance (evolución futura) |
| :--- | :--- |
| Datos clínicos estructurados: signos vitales, síntomas codificados, laboratorio, edad, sexo y antecedentes. | Texto libre de las notas clínicas (NLP), imágenes diagnósticas y datos genómicos. |
| Predicción en línea durante la consulta, en la nube o en el computador del médico. | Integración automática con todos los sistemas de historia clínica de la red. |
| Monitoreo, reentrenamiento y retroalimentación del médico. | Decisiones clínicas automáticas sin intervención del médico. |

---

## 2. Suposiciones Globales

Aplican a todo el pipeline; cada etapa agrega las suyas.

| ID | Suposición | Implicación en el pipeline |
| :--- | :--- | :--- |
| **S1** | El sistema es una herramienta de **apoyo al diagnóstico**: el médico toma siempre la decisión final. | No hay decisiones automáticas. Cada predicción se registra con su versión de modelo y se muestra con su confianza y su explicación. |
| **S2** | Los datos de entrada son **tabulares y estructurados**. | Los modelos basados en árboles son suficientes. No se requiere NLP ni GPU. |
| **S3** | El **equipo es pequeño**: 3 personas de ML / datos, con apoyo de 1 o 2 médicos validadores. | Servicios gestionados y pocas herramientas; cada tecnología debe justificar su costo de mantenimiento. |
| **S4** | Los datos de salud son **datos sensibles** (Ley 1581 de 2012), y el sistema podría clasificarse como **software dispositivo médico** ante el INVIMA. | Anonimización obligatoria antes del entrenamiento y trazabilidad entre cada modelo, sus datos y sus predicciones. |
| **S5** | Las **etiquetas reales llegan tarde**: el diagnóstico confirmado puede tardar semanas o meses. | El monitoreo se apoya en señales indirectas: *drift* de las entradas, distribución de las predicciones y confianza. |
| **S6** | La organización **puede usar un proveedor de nube** y alojar datos seudonimizados en una región que cumpla la regulación. | Entrenamiento, registro de modelos y servicio centralizado corren en AWS ([sección 5](#5-infraestructura-cloud-y-costos)). |
| **S7** | El **modo local** corre en el computador de un consultorio: alrededor de 4 GB de RAM, sin GPU y con conectividad intermitente. | Todo el modelo corre en CPU, con poca memoria y sin conexión; el mismo modelo sirve para ambos modos. |

---

## 3. Diagrama General del Pipeline

Cada nodo indica la etapa (sección 4) y su tecnología principal. Las líneas punteadas son la sincronización del modo local, que ocurre cuando hay conexión.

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

La orquestación (T1: EventBridge y Step Functions) coordina los flujos batch F1–F4. La inferencia durante la consulta es en línea y no pasa por el orquestador.

---

## 4. Etapas del Pipeline

El pipeline sigue el ciclo de vida de ML: **diseño → datos → desarrollo → despliegue → monitoreo y mejora continua**. La orquestación es transversal.

| Fase | Etapa | Propósito |
| :--- | :--- | :--- |
| **Diseño** | [E0. Requisitos y criterios de éxito](#e0-requisitos-y-criterios-de-éxito) | Cuándo el modelo es apto para pacientes. |
| **Datos** | [E1. Ingesta de datos](#e1-ingesta-de-datos) | Traer los datos de sus fuentes. |
| | [E2. Anonimización y gobierno de datos](#e2-anonimización-y-gobierno-de-datos) | Proteger la identidad del paciente. |
| | [E3. Validación y calidad de datos](#e3-validación-y-calidad-de-datos) | Detener datos corruptos. |
| | [E4. Ingeniería de características y versionamiento](#e4-ingeniería-de-características-y-versionamiento) | Mismas variables en entrenamiento y producción. |
| **Desarrollo** | [E5. Entrenamiento y experimentación](#e5-entrenamiento-y-experimentación) | Entrenar para enfermedades comunes y huérfanas. |
| | [E6. Evaluación y *quality gate*](#e6-evaluación-y-quality-gate) | Decidir si un modelo pasa a producción. |
| | [E7. Registro de modelos](#e7-registro-de-modelos) | Trazabilidad, promoción y reversión. |
| **Despliegue** | [E8. CI/CD](#e8-cicd) | Probar y desplegar código e infraestructura. |
| | [E9. Despliegue y consumo del modelo](#e9-despliegue-y-consumo-del-modelo) | Llevar el modelo al médico, en nube o local. |
| **Monitoreo y mejora continua** | [E10. Monitoreo](#e10-monitoreo) | Detectar fallas, *drift* y degradación. |
| | [E11. Retroalimentación y reentrenamiento](#e11-retroalimentación-y-reentrenamiento) | Reentrenar de forma controlada. |
| **Transversal** | [T1. Orquestación](#t1-orquestación) | Programar y encadenar los procesos. |

Cada etapa indica su **objetivo**, su **proceso**, sus **suposiciones** (además de S1–S7) y sus **decisiones tecnológicas**, con las alternativas descartadas.

### Fase de Diseño

#### E0. Requisitos y criterios de éxito

**Objetivo.** Fijar, antes de entrenar, los criterios medibles que un modelo debe cumplir para usarse con pacientes. El *quality gate* (E6) y el monitoreo (E10) los leen del mismo archivo.

| Criterio | Umbral inicial | Razón |
| :--- | :--- | :--- |
| Recall de `AGUDA`, `CRÓNICA` y `TERMINAL` | Al menos 0,90 por estado | Un falso negativo en estos estados es el error más costoso. |
| F1 macro de los 5 estados | Al menos 0,75 | Evita sacrificar los estados poco frecuentes. |
| Recall / precisión de la alerta de enfermedad huérfana | Al menos 0,80 / al menos 0,20 | Prioriza no omitir una enfermedad rara; 1 de cada 5 alertas correcta es tolerable. |
| Error de calibración esperado (ECE) | Como máximo 0,05 | La confianza mostrada debe corresponder a la realidad. |
| Diferencia de Recall entre subgrupos (sexo, edad, zona urbana / rural) | Como máximo 5 puntos porcentuales | El modelo no debe funcionar peor para un grupo de pacientes. |
| Latencia (percentil 95) | Menos de 1 s en nube y menos de 2 s en modo local | La predicción se usa durante la consulta. |
| Disponibilidad del servicio en nube | Al menos 99,5 % mensual | Los consultorios sin modo local dependen de él. |

**Proceso.** El equipo de ML y los médicos validadores acuerdan los umbrales en `config/criterios.yaml`. Cualquier cambio pasa por un *pull request* aprobado por un médico validador.

**Suposiciones.**
- **E0-a.** Los umbrales son una propuesta de diseño, no valores validados clínicamente. *Implicación:* se revisan tras el primer ciclo de entrenamiento; por eso viven en un archivo versionado.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| No usar la exactitud (*accuracy*) global | Con desbalance extremo, un modelo que nunca predice enfermedades huérfanas supera el 99 % de exactitud. | *Accuracy* como criterio. |
| Un archivo YAML versionado en Git para E6 y E10 | Se aprueba y se monitorea con el mismo criterio, con historial de cambios. | Hoja de cálculo: sin trazabilidad. |

### Fase de Datos

#### E1. Ingesta de datos

**Objetivo.** Llevar los datos clínicos de sus fuentes al almacenamiento central, de forma periódica, segura y automática.

| Fuente | Aporta | Frecuencia |
| :--- | :--- | :--- |
| Historia clínica electrónica (HCE) y laboratorios de la red | Signos vitales, síntomas, diagnósticos CIE-10, laboratorio, edad, sexo. | Diaria |
| Registro nacional de enfermedades huérfanas (SIVIGILA / INS) | Casos confirmados de enfermedades huérfanas. | Trimestral |
| Orphanet / Orphadata y ontología HPO | Perfil de síntomas de cada enfermedad rara (sin pacientes). | Semestral |
| Confirmaciones de los médicos (E11) | Diagnósticos confirmados de pacientes atendidos con el sistema. | Diaria |

**Proceso.**
1. En cada hospital, un contenedor de extracción programado lee la HCE y el laboratorio una vez al día, por HL7 FHIR si está disponible o por una exportación CSV acordada.
2. El mismo contenedor seudonimiza los datos (E2), los convierte a Parquet y los sube por HTTPS a la zona `landing` de Amazon S3, cifrados con AWS KMS.
3. Las fuentes externas se cargan con un flujo aparte en la nube (T1). La llegada de cada lote dispara la validación (E3).

**Suposiciones.**
- **E1-a.** Cada hospital permite instalar el contenedor con acceso de solo lectura a su HCE. *Implicación:* requiere un acuerdo con TI de cada hospital; si no se permite, el hospital envía un CSV diario por SFTP, seudonimizado con la misma herramienta.
- **E1-b.** El acceso a SIVIGILA se obtiene por convenio con el INS. *Implicación:* sin convenio, las enfermedades huérfanas dependen de los casos de la red y de Orphanet, con menor desempeño.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Carga batch diaria, sin *streaming* | Unas 5.000 consultas diarias; el reentrenamiento no requiere datos al minuto. | Kafka, Kinesis: infraestructura permanente sin beneficio. |
| Contenedor Docker con Python (pandas) en cada hospital | Se instala igual en cualquier hospital; el equipo ya domina Docker y Python. | Airbyte: otro servidor que operar. |
| HL7 FHIR cuando esté disponible | Estándar de interoperabilidad, en línea con la Ley 2015 de 2020. | SQL directo a la HCE: se rompe con cada actualización. |
| S3 con zonas `landing`, `curated` y `quarantine`, en Parquet y cifrado con KMS | Barato, duradero, cifrado y auditable. | RDS o Redshift: costo fijo innecesario. |
| Sin procesamiento distribuido | 1–2 millones de registros caben en la memoria de una máquina. | Spark / EMR. |

#### E2. Anonimización y gobierno de datos

**Objetivo.** Que ningún dato identificable llegue al entorno de entrenamiento, y controlar quién accede a los datos.

**Proceso.**
1. Dentro del hospital se eliminan los identificadores directos (nombre, documento, dirección, teléfono, número de historia clínica).
2. El identificador del paciente se reemplaza por un **seudónimo HMAC-SHA256** con una llave que **solo conserva el hospital**. El mismo paciente recibe siempre el mismo seudónimo, lo que permite unir sus consultas y confirmaciones (E11) sin conocer su identidad.
3. Se generalizan los cuasi-identificadores: municipio → región y zona; fechas absolutas → intervalos relativos.
4. Antes de enviar cada lote se verifica **k-anonimato con k = 5** sobre edad, sexo, región y diagnóstico; si no se cumple, se generaliza más o se suprime el registro.
5. En la nube, cada rol tiene el mínimo acceso necesario (los científicos de datos solo leen `curated`), cada acceso queda auditado y la retención es automática.

**Suposiciones.**
- **E2-a.** Existe base legal para el uso secundario de los datos (autorización de los pacientes o comité de ética). *Implicación:* es un prerrequisito del proyecto, no una tarea del pipeline.
- **E2-b.** En las enfermedades huérfanas, con pocos pacientes por región, el riesgo de re-identificación es alto. *Implicación:* la generalización es más agresiva, aunque se pierda detalle.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Seudonimizar con HMAC en lugar de borrar el identificador | Permite unir la predicción con la confirmación posterior sin que el equipo de ML pueda re-identificar al paciente. | Borrar el identificador. |
| Python (`hmac`, pandas) y pycanon para el k-anonimato | Datos estructurados (S2): reglas explícitas, probadas con pytest, en el mismo contenedor. | Presidio: orientado a texto libre. ARX: difícil de automatizar. |
| IAM, políticas de S3, CloudTrail y ciclo de vida de S3 | Permisos mínimos, auditoría y retención incluidos en AWS. | Lake Formation: permisos por fila innecesarios con datos seudonimizados. |

#### E3. Validación y calidad de datos

**Objetivo.** Aislar los datos inválidos antes de que lleguen al entrenamiento o al monitoreo.

**Proceso.**
1. Cada lote se valida contra un **esquema** de tipo, rango y obligatoriedad (por ejemplo, temperatura entre 30 y 45 °C, dolor entre 0 y 10, códigos CIE-10 y HPO válidos).
2. Los registros inválidos pasan a `quarantine` con el motivo del rechazo; los válidos, sin duplicados, a `curated`.
3. Si se rechaza más del **5 %** de un lote, se retiene completo y se notifica al equipo: suele indicar un cambio en el sistema de origen.
4. Cada lote produce un reporte de calidad que alimenta el monitoreo (E10).

**Suposiciones.**
- **E3-a.** Los rangos se definen con los médicos y cubren todos los valores fisiológicamente posibles. *Implicación:* un valor extremo pero posible (42 °C) se acepta; uno imposible (60 °C) se rechaza.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Pandera para el esquema | Esquemas en Python junto al código, probados con pytest, sin servidor. | Great Expectations: excesivo para unas 20 variables. |
| El mismo esquema valida el entrenamiento y las peticiones al modelo (E9) | El modelo nunca recibe un dato que habría sido rechazado en entrenamiento, como ya hace el prototipo. | Validar solo en entrenamiento. |
| Cuarentena en lugar de descarte | Permite analizar la causa y reprocesar lo corregible. | Descartar los registros. |

#### E4. Ingeniería de características y versionamiento

**Objetivo.** Calcular las variables igual en entrenamiento y en producción, y versionar cada conjunto de entrenamiento.

**Proceso.**
1. Las transformaciones (unidades, normalización, nulos y codificación de síntomas con términos HPO) viven en un **paquete de Python de características**, con pruebas unitarias. Las variables son signos vitales, duración y severidad de los síntomas, biomarcadores, edad, sexo, zona y presencia de cada síntoma.
2. El paquete se aplica sobre `curated` para producir el conjunto de entrenamiento; **DVC** lo guarda en S3 y deja su *hash* en Git, asociado a cada entrenamiento (E5) y modelo (E7).
3. El servicio (E9) usa la misma versión del paquete para transformar las peticiones.

**Suposiciones.**
- **E4-a.** En la consulta, todas las variables las aporta el médico; el modelo no necesita el historial del paciente. *Implicación:* no se requiere un almacén de características en línea.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Paquete de características compartido (pandas, scikit-learn `Pipeline`) | Evita el *training-serving skew* sin un servicio adicional. | Feature Store: resuelve acceso en línea y trabajo de varios equipos, que no aplican aquí (E4-a, S3). |
| Codificar los síntomas con la ontología HPO | Es el lenguaje de los perfiles de Orphanet, lo que permite buscar enfermedades raras por similitud (E5). | Códigos propios de cada hospital. |
| DVC con almacenamiento en S3 | Responde "¿con qué datos se entrenó este modelo?" (S4) y vincula datos y commit. | Versionado de S3 solo: no vincula datos y código. |

### Fase de Desarrollo

#### E5. Entrenamiento y experimentación

**Objetivo.** Entrenar un modelo que clasifique el estado clínico y alerte sobre posibles enfermedades huérfanas a pesar de los pocos casos.

**Arquitectura del modelo.** Ningún algoritmo resuelve bien los dos extremos, así que el modelo combina tres componentes en un solo artefacto:

| Componente | Qué resuelve | Técnica |
| :--- | :--- | :--- |
| **1. Clasificador de estado clínico** | Asigna uno de los 5 estados con su probabilidad. | LightGBM con pesos por clase y calibración isotónica. |
| **2. Buscador de enfermedades huérfanas** | Compara los síntomas HPO del paciente con los perfiles de cerca de 6.000 enfermedades raras de Orphanet. | Similitud del coseno ponderada por la frecuencia de cada síntoma. Funciona aunque una enfermedad tenga cero pacientes en la red. |
| **3. Detector de casos atípicos** | Identifica pacientes que no se parecen a los casos conocidos. | Isolation Forest sobre las variables del clasificador. |

La **alerta de enfermedad huérfana** se activa si la similitud con una enfermedad rara supera un umbral, o si el paciente es atípico **y** el clasificador tiene baja confianza; sugiere las 3 enfermedades más parecidas. Los umbrales se ajustan en validación para cumplir E0.

**Proceso.**
1. **Partición sin fuga de datos:** los últimos 3 meses se reservan como prueba, y todas las consultas de un paciente quedan en el mismo conjunto.
2. **Desbalance:** pesos por clase inversamente proporcionales a su frecuencia.
3. **Hiperparámetros:** búsqueda bayesiana de 50 intentos, optimizando el F1 macro con la restricción de Recall de E0.
4. **Calibración** de probabilidades y **ajuste de umbrales** de la alerta.
5. **Registro** de parámetros, métricas, *hash* de los datos, commit y artefactos (E7).

**Dónde y con qué recursos.** Los científicos de datos exploran en **SageMaker Studio** sin descargar datos a sus computadores. El entrenamiento corre como **SageMaker Training Job** en una instancia `ml.m5.4xlarge` (16 vCPU, 64 GB de RAM, sin GPU) con capacidad *spot*, y tarda de 2 a 4 horas por ejecución. El costo está en la [sección 5](#5-infraestructura-cloud-y-costos).

**Suposiciones.**
- **E5-a.** Los perfiles de Orphanet describen bien cómo se presentan las enfermedades raras en la población de la red. *Implicación:* si no, la similitud fallará; los casos confirmados (E11) permiten detectarlo y ajustar los umbrales.
- **E5-b.** Con decenas de casos por enfermedad huérfana, sus métricas tienen alta varianza. *Implicación:* se reportan con intervalos de confianza (*bootstrap*), y el *quality gate* usa su límite inferior.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| LightGBM para el clasificador | Alto desempeño en datos tabulares, maneja nulos, entrena en minutos en CPU y es compatible con SHAP. | XGBoost: más lento en CPU. Redes neuronales: no superan a los árboles aquí y son menos explicables. |
| Similitud con perfiles HPO de Orphanet (NumPy / SciPy) | Usa conocimiento médico curado, corre en milisegundos en CPU y es fácil de explicar al médico. | Redes prototípicas / *few-shot*: requieren GPU y más casos. Base de datos vectorial: excesiva para 6.000 perfiles. |
| Pesos por clase para el desbalance | Simples y sin datos falsos. | SMOTE: crea pacientes clínicamente imposibles. |
| scikit-learn (Isolation Forest, calibración) y Optuna (hiperparámetros) | Librerías estándar, sin servidor; Optuna registra cada intento en MLflow. | Búsqueda en malla: más entrenamientos. SageMaker Automatic Model Tuning: costo adicional. |
| SageMaker Training Jobs en CPU con capacidad *spot* | Se paga solo mientras entrena; el código corre en una imagen construida por CI/CD (E8). | EC2 permanente: costo fijo. GPU: innecesaria. |
| SageMaker Studio para experimentar | Acceso controlado por IAM, sin sacar los datos del entorno (S4); se apaga por inactividad. | Notebooks en computadores personales: los datos saldrían del entorno. |

#### E6. Evaluación y *quality gate*

**Objetivo.** Decidir con criterios objetivos si un candidato (*challenger*) puede reemplazar al modelo en producción (*champion*).

**Proceso.**
1. Sobre la prueba temporal se calculan Recall y precisión por estado, F1 macro, PR-AUC, matriz de confusión, calibración y métricas de la alerta huérfana. Si cualquiera incumple E0, el candidato se rechaza.
2. **Equidad:** las mismas métricas por sexo, edad, zona y hospital. Si la diferencia de Recall supera E0, se rechaza.
3. ***Champion* vs. *challenger*:** el candidato no puede empeorar el Recall de `AGUDA`, `CRÓNICA` ni `TERMINAL` en más de 1 punto porcentual frente al modelo en producción.
4. **Explicabilidad:** importancia global y explicaciones SHAP de una muestra, incluidos todos los errores en estados críticos.
5. **Validación clínica:** un médico validador revisa el reporte y aprueba o rechaza; su decisión queda en el registro (E7).

**Suposiciones.**
- **E6-a.** Un médico validador revisa cada candidato en máximo una semana. *Implicación:* un modelo nuevo tarda días en llegar a producción; en salud, la seguridad pesa más que la velocidad.
- **E6-b.** Algunos subgrupos tienen pocos casos. *Implicación:* los de menos de 30 casos se reportan sin bloquear y se marcan para revisión manual.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| No empeorar los estados críticos frente al modelo actual | Mejor F1 macro omitiendo más casos agudos sería un retroceso clínico. | Comparar solo una métrica global. |
| Equidad bloqueante, medida con Fairlearn | Un modelo peor en zonas rurales profundiza una desigualdad; Fairlearn mide cualquier métrica por subgrupo. | Cálculo manual por subgrupo. |
| SHAP para las explicaciones | Exacto y rápido en árboles; la misma explicación se muestra al médico (E9). | LIME: inestable entre ejecuciones. |
| Aprobación del médico como último paso | El médico solo revisa candidatos que ya pasaron los criterios automáticos. | Revisar todos los experimentos. |

#### E7. Registro de modelos

**Objetivo.** Guardar cada modelo con lo necesario para reproducirlo, auditarlo, desplegarlo y revertirlo.

**Proceso.**
1. Cada candidato se registra con el alias `challenger`, junto con el artefacto (tres componentes y paquete de características), el *hash* de los datos, el commit, la imagen de entrenamiento, el reporte de evaluación y la aprobación del médico.
2. Al aprobarse, `champion` pasa a la nueva versión y la anterior queda como `anterior`. F3 (T1) escribe en S3 un archivo `champion.json` con la versión y la ruta del artefacto. **El servicio lee ese archivo, no MLflow**, así que servir el modelo no depende de que MLflow esté encendido.
3. **Reversión (*rollback*):** devolver `champion` a `anterior` y actualizar `champion.json`, sin reconstruir nada (E9).

**Suposiciones.**
- **E7-a.** Se conservan todas las versiones que estuvieron en producción. *Implicación:* pocos megabytes por versión, a cambio de poder auditar cualquier predicción pasada (S4).

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Promover y revertir con alias | Es un cambio de metadatos, sin riesgo de copiar el archivo equivocado. | Copiar archivos de modelo entre entornos. |
| MLflow gestionado en SageMaker, encendido solo en horario laboral y durante F3 | Estándar abierto, integrado con IAM y S3, sin servidor que mantener. Apagarlo fuera de uso reduce su costo a un tercio (sección 5). | MLflow en EC2 propia: mantenimiento. SageMaker Model Registry: separado de los experimentos. Weights & Biases: metadatos fuera de AWS. |

### Fase de Despliegue

#### E8. CI/CD

**Objetivo.** Probar todo cambio de código o infraestructura antes de integrarlo, y llevarlo a producción de forma repetible, revisada y reversible.

Un único repositorio contiene características, entrenamiento, servicio, procesos batch, flujos (T1), infraestructura (Terraform) y criterios (E0). **CI, CD y CT son ciclos distintos:** CI prueba el código, CD lo despliega y CT produce modelos (E11). El modelo no viaja en la imagen (E7), así que un modelo nuevo no obliga a reconstruirla y un cambio de código no obliga a reentrenar.

**Proceso.**
- **En cada *pull request* (CI):** *ruff*; pytest (características, esquemas, modelo y API); prueba de integración que entrena un modelo pequeño con datos sintéticos y lo consulta a través del contenedor; construcción de imágenes y `terraform plan`. Se integra con todo en verde y la aprobación de otro integrante; los cambios en los criterios requieren además un médico validador.
- **En cada integración a `main` (CD):** imágenes a Amazon ECR, con análisis de vulnerabilidades; despliegue en ***staging*** con pruebas de humo (un caso por estado); tras una **aprobación manual**, despliegue gradual en producción con reversión automática si fallan las verificaciones de salud.

El prototipo ya implementa una versión reducida de ambos flujos ([`docs/servicio-docker.md`](docs/servicio-docker.md)).

**Suposiciones.**
- **E8-a.** *Staging* replica producción a menor escala y usa **solo datos sintéticos**. *Implicación:* suma costo, pero no expone datos de salud en pruebas.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| GitHub Actions | El equipo ya lo usa en el prototipo; integrado con los *pull requests*. | Jenkins: otro servidor. CodePipeline: saca la revisión de GitHub. |
| Amazon ECR para producción | Privado, en la región, con IAM y análisis de vulnerabilidades. | GitHub Packages (prototipo): permisos fuera de IAM. |
| Terraform (estado en S3) | Declarativo, revisable con `plan` y reproducible para *staging* y producción. | CloudFormation: verboso. CDK: difícil de revisar. Consola: no auditable. |
| OIDC entre GitHub Actions y AWS | Credenciales temporales, sin llaves guardadas. | Llaves de larga duración. |
| Aprobación manual antes de producción (GitHub Environments) | Un error afecta pacientes; queda registro de quién aprobó. | Despliegue automático a producción. |

#### E9. Despliegue y consumo del modelo

**Objetivo.** Entregar la predicción al médico en menos de 1 segundo, desde la nube o desde un computador sin conexión estable.

**Una sola imagen, dos modos.** API REST en Flask, evolución del prototipo, en **una única imagen Docker**. Al arrancar descarga de S3 el modelo que indica `champion.json` (E7). Ambos modos usan el mismo paquete de características (E4) y el mismo esquema de validación (E3).

| | **Modo nube (por defecto)** | **Modo local** |
| :--- | :--- | :--- |
| **Para quién** | Hospitales con conexión estable y sistemas de historia clínica que se integren por API. | Consultorios rurales con conectividad intermitente (S7). |
| **Dónde corre** | AWS `sa-east-1` (São Paulo): ECS Fargate, 2 tareas de 1 vCPU y 2 GB en 2 zonas de disponibilidad, detrás de un Application Load Balancer con HTTPS; escala hasta 4 tareas. | Computador del consultorio con Docker, instalado una vez por TI del hospital. |
| **Acceso** | Médicos con Amazon Cognito; sistemas externos con credenciales OAuth. AWS WAF filtra el tráfico malicioso. | Solo desde el mismo computador (`localhost`). |
| **Actualización del modelo** | Al promover un `champion`, F3 fuerza un nuevo despliegue de ECS sin cortar el servicio. | Una vez al día, si hay conexión, revisa `champion.json` y descarga el modelo a través de la API de la nube con el usuario del médico (sin credenciales de AWS en el computador). Sin conexión usa el último modelo. |
| **Registro de predicciones** | CloudWatch Logs, con la versión del modelo; F2 lo lleva a S3 para el monitoreo (E10). | Archivo local, como el prototipo, sincronizado a S3 al volver la conexión. |

**Respuesta de la API (`POST /predecir`).** Estado clínico (`NO ENFERMO`, `ENFERMEDAD LEVE`, `ENFERMEDAD AGUDA`, `ENFERMEDAD CRÓNICA` o `ENFERMEDAD TERMINAL`) con la probabilidad de cada uno, nivel de confianza, alerta de enfermedad huérfana con las 3 más parecidas, los 3 factores que más pesaron (SHAP) y la versión del modelo. Una petición que no cumple el esquema recibe un error. El contrato se documenta en un archivo OpenAPI versionado, para que los hospitales integren sus sistemas.

**Suposiciones.**
- **E9-a.** La petición no trae nombre ni documento, solo el seudónimo del paciente (E2) calculado en el hospital, que permite unir la predicción con su diagnóstico confirmado (E11). *Implicación:* el servicio nunca maneja datos que identifiquen directamente al paciente (S4).
- **E9-b.** Un consultorio puede pasar días sin conexión. *Implicación:* la interfaz muestra la fecha del modelo en uso y avisa si tiene más de 30 días.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Flask con Gunicorn | Continuidad con el prototipo ya probado; su desempeño sobra para esta carga. | FastAPI: obligaría a reescribir el servicio sin ganancia a esta escala. |
| Una sola imagen para los dos modos | Un solo artefacto que probar y la misma predicción en nube y local (S7). | Aplicación de escritorio aparte: doble código. |
| ECS Fargate | Contenedores sin servidores, la misma tecnología de los procesos batch (T1). | EKS: sobredimensionado para 2 a 4 tareas. Endpoints de SageMaker: más costosos y sin formulario web. Lambda: arranques en frío. |
| Amazon Cognito y AWS WAF | Autenticación y protección gestionadas, sin código propio de seguridad. | Usuarios gestionados por la aplicación. |
| Docker en el modo local | Misma imagen de producción; Rancher Desktop o Podman si la licencia de Docker Desktop no aplica. | Instalar Python en cada computador. |

### Fase de Monitoreo y Mejora Continua

#### E10. Monitoreo

**Objetivo.** Detectar a tiempo que el servicio falla, que los datos cambiaron o que el modelo perdió desempeño, y saber qué hacer en cada caso.

| Capa | Señales | Umbral → acción |
| :--- | :--- | :--- |
| **1. Servicio** (tiempo real) | Latencia p95, errores 5xx, disponibilidad, CPU y memoria. | Latencia p95 mayor a 1 s o errores por encima del 1 % → alerta inmediata. |
| **2. Calidad de las entradas** (tiempo real) | Nulos, valores fuera de rango y peticiones rechazadas por el esquema, por hospital. | Rechazos por encima del 5 % en un hospital → alerta (posible cambio en su sistema). |
| **3. *Drift* de datos y de predicciones** (diario, F2) | Numéricas: Kolmogorov-Smirnov y Wasserstein. Categóricas y síntomas HPO: Jensen-Shannon. Además, distribución de estados predichos, confianza media y tasa de alertas huérfanas, frente a los datos de entrenamiento del `champion`. | *Drift* en al menos el 30 % de las variables, o en una crítica (temperatura, biomarcadores) → alerta y evaluación de reentrenamiento (E11). |
| **4. Desempeño real y equidad** (mensual) | Recall por estado y por subgrupo (Fairlearn), con los diagnósticos confirmados (S5). | Por debajo de E0 → *rollback* a `anterior` (E7) y reentrenamiento. |

**Tipos de *concept drift*.**

| Tipo | Ejemplo | Cómo se detecta |
| :--- | :--- | :--- |
| **Súbito** | Brote epidémico o cambio de protocolo de laboratorio. | Salto de un día a otro en predicciones o variables. |
| **Gradual / incremental** | Envejecimiento de la población o nuevos tratamientos. | Tendencia sostenida en la comparación semanal. |
| **Recurrente** | Temporadas de lluvias y picos de dengue. | Comparación contra la misma temporada del año anterior, para no reentrenar por un patrón conocido. |

**Análisis de causa raíz y dashboards.** Ante una alerta se descarta en orden: **infraestructura** (errores y latencia), **datos de un hospital** (si el problema se concentra en uno, se contacta al hospital antes de tocar el modelo) y **modelo** (si aparece en toda la red, se evalúa reentrenar). Cada audiencia tiene su vista: el equipo técnico, un dashboard de CloudWatch (capas 1 y 2); el equipo de ML, el reporte diario de Evidently (capa 3); los médicos validadores, un reporte mensual de desempeño y equidad (capa 4).

**Suposiciones.**
- **E10-a.** Parte de los casos recibe diagnóstico confirmado en 1 a 3 meses. *Implicación:* mientras tanto, las capas 2 y 3 son la alerta temprana.
- **E10-b.** Los umbrales de alerta iniciales son una propuesta. *Implicación:* se ajustan en los primeros meses para evitar la fatiga por falsas alarmas.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Evidently AI para *drift* y calidad | Librería abierta que implementa KS, Wasserstein y Jensen-Shannon y genera reportes; corre dentro de F2, sin servidor. | SageMaker Model Monitor: pensado para endpoints de SageMaker. Arize / WhyLabs: datos fuera de AWS. |
| Amazon CloudWatch para servicio y alarmas | Ya recoge métricas de ECS y del balanceador. | Prometheus y Grafana: hay que operarlos. |
| Amazon SNS para los avisos | Mismo canal de T1 (correo y chat). | PagerDuty: innecesario para un servicio de apoyo (S1). |

#### E11. Retroalimentación y reentrenamiento

**Objetivo.** Convertir lo que pasa después de cada predicción en datos útiles, y reentrenar solo cuando haga falta, con los mismos controles de un modelo nuevo.

**Proceso.**
1. **Respuesta del médico:** opcionalmente marca la predicción como "de acuerdo", "en desacuerdo" o "pendiente".
2. **Diagnóstico confirmado:** el código CIE-10 y el estado final llegan en los lotes del hospital (E1) y se unen con la predicción mediante el seudónimo del paciente (E2).
3. **Alertas huérfanas:** cada alerta confirmada o descartada se revisa aparte y ajusta los umbrales de la alerta (E5).
4. **Reentrenamiento:** F3 (T1) entrena con **todos** los datos acumulados; el candidato pasa por el mismo *quality gate* (E6) y la misma aprobación médica.

| Disparador (basta uno) | Condición |
| :--- | :--- |
| **Horario** | Una vez al mes. |
| ***Drift*** | Alerta de la capa 3 (E10) atribuida al modelo, no a un hospital. |
| **Etiquetas nuevas** | Al menos 5.000 diagnósticos confirmados nuevos, o al menos 10 casos de enfermedad huérfana. |
| **Desempeño** | Capa 4 por debajo de E0, después de revertir a `anterior`. |

**Suposiciones.**
- **E11-a.** Las respuestas del médico están sesgadas: no siempre responde, y tiende a hacerlo cuando no está de acuerdo. *Implicación:* sirven para monitorear y priorizar revisiones, **no como etiquetas**; solo entrenan los diagnósticos confirmados.
- **E11-b.** Si los médicos confían en el modelo, sus diagnósticos pueden parecerse a lo que predijo. *Implicación:* cada mes se audita una muestra aleatoria de casos confirmados y se vigila si el acuerdo con el modelo sube sin que mejore el desempeño real.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Confirmaciones en S3, versionadas con DVC | Mismo almacenamiento y versionamiento del resto de los datos. | Base de datos aparte: otro componente. |
| Reentrenar por disparadores | Cada modelo nuevo se evalúa y aprueba antes de llegar al médico. | Aprendizaje en línea: sin evaluación ni aprobación (S1, S4). |
| Etiquetas del diagnóstico confirmado en la historia clínica | La etiqueta ya existe y la registra el médico tratante. | Label Studio: duplica ese trabajo. |

### Proceso Transversal

#### T1. Orquestación

**Objetivo.** Ejecutar sin intervención manual los procesos recurrentes: dispararlos, encadenar sus pasos, reintentar los que fallen y avisar cuando algo no se recupere.

El procesamiento es **batch** para ingesta, validación, monitoreo y entrenamiento, y **en línea** para la inferencia (E9), que no pasa por el orquestador. No hay *streaming*.

| Flujo | Disparador | Pasos |
| :--- | :--- | :--- |
| **F1. Validación de lotes** | Llegada de un archivo a `landing`. | Validar → `curated` o `quarantine` → reporte → notificar si se retiene el lote (E3). |
| **F2. Monitoreo diario** | Todos los días a las 6:00. | *Drift* y calidad del día anterior → métricas → alertas (E10). |
| **F3. Reentrenamiento** | Disparadores de E11. | Datos → entrenar → evaluar → `challenger` → **esperar al médico** → `champion` y `champion.json` (E4–E7). |
| **F4. Fuentes externas** | Trimestral (SIVIGILA) y semestral (Orphadata). | Descargar → seudonimizar o actualizar perfiles → validar (E1, E3). |

**Proceso.** EventBridge dispara cada flujo por evento u horario. Step Functions ejecuta los pasos: los batch como tareas de ECS Fargate y el entrenamiento como SageMaker Training Job. Cada paso se reintenta hasta 3 veces; si falla definitivamente, SNS avisa al equipo. En F3, Step Functions espera la aprobación del médico. Los flujos se definen como código y se despliegan con CI/CD (E8).

**Suposiciones.**
- **T1-a.** Son pocos flujos (4) y cambian poco. *Implicación:* no se necesita un orquestador para muchos equipos y cientos de flujos.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Amazon EventBridge para disparar | Sin servidor e integrado con S3 y Step Functions. | *Cron* de GitHub Actions: horarios imprecisos y mezcla CI/CD con operación. |
| AWS Step Functions para encadenar | Reintentos, espera de aprobación y visibilidad de cada ejecución, por pocos dólares al mes. | SageMaker Pipelines: solo cubre F3. Prefect / Dagster: servidor o servicio de pago. |
| ECS Fargate para los procesos batch | Sin límite de duración, con las imágenes de CI/CD. | Lambda: límites de 15 minutos y 10 GB. |
| No usar Apache Airflow | Amazon MWAA cuesta cientos de dólares al mes aunque no corra nada, y autogestionado exige varios servidores; excesivo para 4 flujos y 3 personas. | Sería adecuado con decenas de flujos o varios equipos. |

---

## 5. Infraestructura Cloud y Costos

Toda la infraestructura corre en **AWS, región `sa-east-1` (São Paulo)**, la más cercana a Colombia, se define con Terraform (E8) y se duplica a menor escala para *staging*. El modo local solo requiere Docker.

**Contenedores.** Tres imágenes Docker, construidas por CI/CD y guardadas en Amazon ECR:

| Imagen | Contenido | Dónde corre |
| :--- | :--- | :--- |
| `servicio` | API Flask, paquete de características y esquema de validación. | ECS Fargate (nube) y Docker en el consultorio (local). |
| `batch` | Validación, monitoreo con Evidently y descarga de fuentes externas. | Tareas de ECS Fargate de F1, F2 y F4. |
| `entrenamiento` | Entrenamiento, evaluación y registro del modelo. | SageMaker Training Jobs (F3). |

**Costo mensual estimado.** Órdenes de magnitud para la carga de la [sección 1.2](#12-problema-cuantificado), a confirmar con la AWS Pricing Calculator. São Paulo es entre 30 % y 50 % más cara que las regiones de Estados Unidos.

| Componente | Tamaño | USD / mes (aproximado) |
| :--- | :--- | ---: |
| Servicio en producción (ECS Fargate) | 2 tareas de 1 vCPU y 2 GB, 24/7; hasta 4 en picos | 100 |
| *Staging* (ECS Fargate) | 1 tarea, solo en horario laboral | 20 |
| Application Load Balancer | Producción y *staging* | 50 |
| NAT Gateway | 1, para que las tareas en subredes privadas salgan a internet | 50 |
| AWS WAF y Amazon Cognito | Alrededor de 300 médicos; Cognito no cobra a esta escala | 15 |
| SageMaker Training Jobs (*spot*) | 1 a 3 ejecuciones de 2–4 h en `ml.m5.4xlarge` | 20 |
| SageMaker Studio | 3 personas; se apaga por inactividad | 40 |
| MLflow gestionado | Servidor más pequeño, solo en horario laboral y durante F3 | 150 |
| S3, KMS, ECR, CloudWatch, Step Functions, EventBridge, SNS y tareas batch | Pocos cientos de GB; flujos cortos y diarios | 50 |
| **Total** | | **Alrededor de 500** |

**Cómo se controla el costo.** Entrenamiento *spot* solo cuando hay un disparador (E11); *staging*, MLflow y Studio se apagan fuera de uso; ningún componente con costo fijo alto (Kubernetes, Spark o Airflow gestionado). Con MLflow encendido 24/7, el total subiría a unos USD 800. El modo local no tiene costo de nube.

---

## 6. Prototipo Implementado

El repositorio incluye un prototipo funcional del servicio, documentado en [`docs/servicio-docker.md`](docs/servicio-docker.md), que sirve de punto de partida para E9.

| Ya demuestra | Todavía es propuesta |
| :--- | :--- |
| Servicio Flask en Docker con los 5 estados clínicos, formulario web y API REST. | Un modelo entrenado: el prototipo usa reglas fijas, no LightGBM ni la similitud con Orphanet. |
| Validación de las entradas y registro de cada predicción. | Infraestructura en AWS, monitoreo y reentrenamiento. |
| Pruebas con pytest y CI/CD con GitHub Actions. | Publicación en Amazon ECR: el prototipo publica en GitHub Container Registry. |
