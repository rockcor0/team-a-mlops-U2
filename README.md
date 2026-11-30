# Pipeline de MLOps para Diagnóstico Clínico de Enfermedades Comunes y Huérfanas (Versión 2)

**Asignatura:** Electiva III — MLOps Engineering (Maestría en Inteligencia Artificial Aplicada)  

**Integrantes:**
- David Valencia – davidvalenciaj@gmail.com
- Alonso Arbeláez – alonsoarbelaez@gmail.com
- Ricardo Delgado – ridel007@gmail.com

---

Este repositorio contiene la reestructuración de la propuesta de pipeline de MLOps presentada en la semana 1 del curso, actualizada con lo aprendido a lo largo de las unidades. Está escrita para que un equipo de tecnología pueda evaluar su viabilidad y decidir si la implementa.

| Documento | Contenido |
| :--- | :--- |
| Este `README.md` | Propuesta completa del pipeline (versión 2): suposiciones, etapas, tecnologías justificadas, infraestructura, costos y diagrama general. |
| [`CHANGELOG.md`](CHANGELOG.md) | Cambios entre la propuesta original y la versión 2. |
| [`propuesta-v1/`](propuesta-v1/) | Propuesta original de la semana 1, sin modificaciones. |
| [`docs/servicio-docker.md`](docs/servicio-docker.md) | Prototipo implementado: servicio clínico en Docker con CI/CD (cómo construirlo, correrlo y consultarlo). |

---

## Resumen Ejecutivo (Decisión Go/No-Go)

| | |
| :--- | :--- |
| **Qué se propone** | Un sistema de apoyo al diagnóstico para una red de unos 10 hospitales. Clasifica el estado clínico del paciente y alerta sobre posibles enfermedades huérfanas, desde la nube o desde el computador del consultorio cuando no hay conexión. El médico siempre toma la decisión final. |
| **Recomendación** | **Go condicionado:** empezar con un piloto en 1 o 2 hospitales y extenderlo a toda la red solo si el piloto cumple los criterios de éxito (E0). |
| **Costo y equipo** | Alrededor de USD 500 al mes en AWS (sección 5). 3 personas de ML y datos, con el apoyo de 1 o 2 médicos validadores. Sin GPU ni componentes con costo fijo alto. |
| **Condiciones para el Go** (si falta una, la decisión es No-Go) | Convenios de uso de datos firmados con los hospitales. Aprobación del comité de ética. Concepto del INVIMA sobre si el sistema es un dispositivo médico. Médicos validadores con tiempo asignado. Un primer modelo que cumpla los criterios de E0 con datos históricos. |

**Principales riesgos y su mitigación.**

| Riesgo | Mitigación |
| :--- | :--- |
| Muy pocos casos de enfermedades huérfanas para entrenar. | Similitud con los perfiles de síntomas de Orphanet, que no requiere casos (E5). |
| Los diagnósticos confirmados llegan semanas o meses después. | Monitoreo del *drift* de datos y de predicciones como alerta temprana (E10). |
| El modelo funciona peor para algún grupo de pacientes. | La equidad entre subgrupos es un criterio que bloquea el paso a producción (E6). |
| Un modelo defectuoso llega a producción. | Aprobación médica antes de cada cambio y reversión inmediata a la versión anterior (E7). |

---

## 1. Problema y Alcance

### 1.1 Problema

En medicina existe abundante información de pacientes para las **enfermedades comunes**, pero muy poca para las **enfermedades huérfanas** (raras). Se requiere un modelo que, a partir de los síntomas y datos clínicos de un paciente, estime si es posible que sufra alguna enfermedad, y que funcione en ambos extremos: con muchos datos y con muy pocos.

El reto central no es solo entrenar el modelo, sino sostenerlo en producción: los datos de las enfermedades huérfanas crecen lentamente, las etiquetas confirmadas llegan tarde y un error de omisión (decirle `NO ENFERMO` a un paciente enfermo) tiene un costo clínico alto.

### 1.2 Problema cuantificado

Estas cifras son estimaciones de diseño (ver [Suposiciones Globales](#2-suposiciones-globales)). Definen el tamaño de la solución y, con ello, qué tecnologías se justifican y cuáles serían sobreingeniería.

| Dimensión | Valor estimado | Consecuencia para el diseño |
| :--- | :--- | :--- |
| **Usuarios** | Red de unos 10 hospitales / IPS en Colombia y alrededor de 300 médicos, incluidos consultorios rurales con conectividad intermitente. | Dos modos de uso: servicio en la nube y ejecución local en el consultorio. |
| **Datos de enfermedades comunes** | Entre 1 y 2 millones de consultas anonimizadas. | Caben en una sola máquina; no se requiere procesamiento distribuido. |
| **Datos de enfermedades huérfanas** | Decenas a cientos de casos confirmados por enfermedad (red y registro nacional SIVIGILA). Orphanet aporta perfiles de síntomas por enfermedad, no pacientes. | Un clasificador supervisado convencional no basta; se requieren técnicas para pocos datos. |
| **Carga en producción** | Hasta unas 5.000 predicciones diarias. | Un servicio con pocas réplicas es suficiente. |
| **Latencia** | Menos de 1 segundo por paciente, durante la consulta. | Inferencia en línea petición-respuesta (API REST); no se requiere *streaming*. |

### 1.3 Salida del modelo

Para cada paciente el sistema entrega:

1. **Estado clínico**: `NO ENFERMO`, `ENFERMEDAD LEVE`, `ENFERMEDAD AGUDA`, `ENFERMEDAD CRÓNICA` o `ENFERMEDAD TERMINAL` (los mismos 5 estados del [prototipo implementado](docs/servicio-docker.md)).
2. **Alerta de posible enfermedad huérfana**, con las enfermedades raras más parecidas al cuadro del paciente.
3. **Nivel de confianza** de la predicción.
4. **Explicación**: las variables que más pesaron en el resultado (valores SHAP).

### 1.4 Alcance

| Dentro del alcance | Fuera del alcance (evolución futura) |
| :--- | :--- |
| Datos clínicos estructurados: signos vitales, síntomas codificados, laboratorio, edad, sexo y antecedentes. | Texto libre de las notas clínicas (NLP), imágenes diagnósticas y datos genómicos. |
| Predicción en línea durante la consulta, en la nube o en el computador del médico. | Integración automática con todos los sistemas de historia clínica de la red. |
| Monitoreo, reentrenamiento y retroalimentación del médico. | Decisiones clínicas automáticas sin intervención del médico. |

---

## 2. Suposiciones Globales

Estas suposiciones aplican a todo el pipeline; cada etapa agrega las suyas. Se identifican con un código (S1, S2, …) para referenciarlas desde el resto del documento.

| ID | Suposición | Implicación en el pipeline |
| :--- | :--- | :--- |
| **S1** | El sistema es una herramienta de **apoyo al diagnóstico**: el médico toma siempre la decisión final. | No hay decisiones automáticas sobre el paciente. Cada predicción se registra con su versión de modelo para auditoría, y se muestra con su confianza y su explicación. |
| **S2** | Los datos de entrada son **tabulares y estructurados**. El texto libre queda fuera de esta versión. | Los modelos basados en árboles de decisión son suficientes. No se requiere infraestructura de NLP ni GPU. |
| **S3** | El **equipo es pequeño**: 3 personas de ML / datos, con apoyo de 1 o 2 médicos validadores. | Se prefieren servicios gestionados y pocas herramientas. Cada tecnología adicional debe justificar su costo de mantenimiento. |
| **S4** | Aplica la regulación colombiana: los datos de salud son **datos sensibles** según la Ley 1581 de 2012 (Habeas Data), y el sistema podría clasificarse como **software dispositivo médico** ante el INVIMA. | La anonimización es obligatoria antes del entrenamiento. Debe existir trazabilidad entre cada versión del modelo, sus datos de entrenamiento y sus predicciones. |
| **S5** | Las **etiquetas reales llegan tarde**: el diagnóstico confirmado puede tardar semanas o meses. | El desempeño real (*concept drift*) no se mide en tiempo real; el monitoreo se apoya en señales indirectas: drift de las entradas, distribución de las predicciones y confianza. |
| **S6** | La organización **puede usar un proveedor de nube** y alojar datos seudonimizados en una región que cumpla la regulación. | El entrenamiento, el registro de modelos y el servicio centralizado corren en la nube. El proveedor elegido es AWS (ver [Infraestructura Cloud y Costos](#5-infraestructura-cloud-y-costos)). |
| **S7** | El **modo local** corre en el computador de un consultorio: alrededor de 4 GB de RAM, sin GPU y con conectividad intermitente. | Todos los componentes del modelo deben correr en CPU, con poca memoria y sin conexión; así, el mismo modelo sirve para ambos modos. |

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

El pipeline sigue el ciclo de vida de Machine Learning: **diseño → datos → desarrollo → despliegue → monitoreo y mejora continua**, y se cierra con la retroalimentación del médico y el reentrenamiento. La orquestación es transversal a todas las fases.

| Fase | Etapa | Propósito |
| :--- | :--- | :--- |
| **Diseño** | [E0. Requisitos y criterios de éxito](#e0-requisitos-y-criterios-de-éxito) | Definir cuándo el modelo es "suficientemente bueno" para usarse con pacientes. |
| **Datos** | [E1. Ingesta de datos](#e1-ingesta-de-datos) | Traer los datos clínicos de sus fuentes al pipeline. |
| | [E2. Anonimización y gobierno de datos](#e2-anonimización-y-gobierno-de-datos) | Proteger la identidad del paciente y controlar el acceso. |
| | [E3. Validación y calidad de datos](#e3-validación-y-calidad-de-datos) | Detener datos corruptos antes de que lleguen al modelo. |
| | [E4. Ingeniería de características y versionamiento](#e4-ingeniería-de-características-y-versionamiento) | Calcular las variables igual en entrenamiento y producción, y versionar los datos. |
| **Desarrollo** | [E5. Entrenamiento y experimentación](#e5-entrenamiento-y-experimentación) | Entrenar los modelos para enfermedades comunes y huérfanas. |
| | [E6. Evaluación y *quality gate*](#e6-evaluación-y-quality-gate) | Decidir con criterios objetivos si un modelo pasa a producción. |
| | [E7. Registro de modelos](#e7-registro-de-modelos) | Guardar cada modelo con su trazabilidad completa. |
| **Despliegue** | [E8. CI/CD](#e8-cicd) | Probar y desplegar automáticamente el código y la infraestructura. |
| | [E9. Despliegue y consumo del modelo](#e9-despliegue-y-consumo-del-modelo) | Poner el modelo al alcance del médico, en la nube o en su computador. |
| **Monitoreo y mejora continua** | [E10. Monitoreo](#e10-monitoreo) | Detectar fallas, cambios en los datos y degradación del modelo. |
| | [E11. Retroalimentación y reentrenamiento](#e11-retroalimentación-y-reentrenamiento) | Convertir diagnósticos confirmados en etiquetas y reentrenar de forma controlada. |
| **Transversal** | [T1. Orquestación](#t1-orquestación) | Programar y encadenar los procesos automáticos. |

Cada etapa indica su **objetivo**, su **proceso**, sus **suposiciones** propias (además de S1–S7) y sus **decisiones tecnológicas**, con la justificación y las alternativas descartadas.

### Fase de Diseño

#### E0. Requisitos y criterios de éxito

**Objetivo.** Fijar, antes de entrenar, los criterios medibles que un modelo debe cumplir para usarse con pacientes. El *quality gate* (E6) y las alertas de monitoreo (E10) los leen del mismo archivo.

| Criterio | Umbral inicial | Razón |
| :--- | :--- | :--- |
| Recall de `AGUDA`, `CRÓNICA` y `TERMINAL` | Al menos 0,90 por estado | Un falso negativo en estos estados es el error más costoso. |
| F1 macro de los 5 estados | Al menos 0,75 | Evita sacrificar los estados poco frecuentes. |
| Recall / precisión de la alerta de enfermedad huérfana | Al menos 0,80 / al menos 0,20 | Prioriza no omitir una enfermedad rara, con falsas alarmas tolerables (1 de cada 5 alertas es correcta). |
| Error de calibración esperado (ECE) | Como máximo 0,05 | La confianza mostrada al médico debe corresponder a la realidad. |
| Diferencia de Recall entre subgrupos (sexo, edad, zona urbana / rural) | Como máximo 5 puntos porcentuales | El modelo no debe funcionar peor para un grupo de pacientes. |
| Latencia (percentil 95) | Menos de 1 s en nube y menos de 2 s en modo local | La predicción se usa durante la consulta. |
| Disponibilidad del servicio en nube | Al menos 99,5 % mensual | Los consultorios sin modo local dependen de él. |

**Proceso.** El equipo de ML y los médicos validadores acuerdan los umbrales, que se guardan en `config/criterios.yaml` dentro del repositorio. Cualquier cambio pasa por un *pull request* aprobado por un médico validador.

**Suposiciones.**
- **E0-a.** Los umbrales son una propuesta de diseño, no valores validados clínicamente. *Implicación:* se revisan con los médicos tras el primer ciclo de entrenamiento; por eso viven en un archivo versionado y no en el código.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| No usar la exactitud (*accuracy*) global | Con desbalance extremo, un modelo que nunca predice enfermedades huérfanas supera el 99 % de exactitud. | *Accuracy* como criterio. |
| Un solo archivo YAML versionado en Git para E6 y E10 | El modelo se aprueba y se monitorea con el mismo criterio; queda el historial de quién cambió qué. | Hoja de cálculo o documento: el pipeline no lo puede leer y no deja trazabilidad. |

### Fase de Datos

#### E1. Ingesta de datos

**Objetivo.** Llevar los datos clínicos desde sus fuentes al almacenamiento central, de forma periódica, segura y sin intervención manual.

| Fuente | Aporta | Frecuencia |
| :--- | :--- | :--- |
| Historia clínica electrónica (HCE) y laboratorios de la red | Signos vitales, síntomas, diagnósticos CIE-10, laboratorio, edad, sexo. | Diaria |
| Registro nacional de enfermedades huérfanas (SIVIGILA / INS) | Casos confirmados de enfermedades huérfanas. | Trimestral |
| Orphanet / Orphadata y ontología HPO | Perfil de síntomas de cada enfermedad rara (no contiene pacientes). | Semestral |
| Confirmaciones de los médicos (E11) | Diagnósticos confirmados de pacientes atendidos con el sistema. | Diaria |

**Proceso.**
1. En cada hospital, un contenedor de extracción programado lee la HCE y el laboratorio una vez al día: por HL7 FHIR si el hospital lo ofrece, o por una exportación CSV acordada.
2. El mismo contenedor seudonimiza los datos (E2) antes de que salgan del hospital, los convierte a Parquet y los sube por HTTPS a la zona `landing` de Amazon S3, cifrados con AWS KMS.
3. Las fuentes externas (SIVIGILA, Orphadata) se cargan con un flujo separado en la nube (T1).
4. La llegada de cada lote dispara la validación (E3).

**Suposiciones.**
- **E1-a.** Cada hospital permite instalar el contenedor con acceso de solo lectura a su HCE. *Implicación:* requiere un acuerdo con TI de cada hospital; si no se permite, el hospital envía un CSV diario por SFTP, seudonimizado con la misma herramienta.
- **E1-b.** El acceso a SIVIGILA se obtiene por convenio con el INS. *Implicación:* sin convenio, las enfermedades huérfanas dependen solo de los casos de la red y de Orphanet, y su desempeño será menor.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Carga batch diaria, sin *streaming* | Unas 5.000 consultas diarias y reentrenamientos que no requieren datos al minuto. | Apache Kafka, Amazon Kinesis: infraestructura permanente sin beneficio. |
| Contenedor Docker con Python (pandas) en cada hospital | Se instala igual en cualquier hospital; el equipo ya domina Docker y Python. | Airbyte: requiere operar un servidor adicional. |
| HL7 FHIR cuando esté disponible | Estándar de interoperabilidad de historias clínicas, en línea con la Ley 2015 de 2020. | Consultas SQL directas a la HCE: se rompen con cada actualización del proveedor. |
| Amazon S3 con zonas `landing`, `curated` y `quarantine`, en Parquet y cifrado con KMS | Almacenamiento barato y duradero, con cifrado y auditoría; Parquet reduce costo frente a CSV. | Amazon RDS o Redshift: costo fijo y capacidad innecesarios para cargas batch. |
| Sin procesamiento distribuido | 1–2 millones de registros caben en la memoria de una máquina. | Apache Spark / Amazon EMR. |

#### E2. Anonimización y gobierno de datos

**Objetivo.** Garantizar que ningún dato identificable llegue al entorno de entrenamiento y controlar quién accede a los datos.

**Proceso.**
1. Dentro del hospital se eliminan los identificadores directos (nombre, documento, dirección, teléfono, número de historia clínica).
2. El identificador del paciente se reemplaza por un **seudónimo HMAC-SHA256** calculado con una llave que **solo conserva el hospital**. El mismo paciente recibe siempre el mismo seudónimo, lo que permite unir sus consultas y sus confirmaciones posteriores (E11) sin conocer su identidad.
3. Se generalizan los cuasi-identificadores: municipio → región y zona (urbana / rural); fechas absolutas → intervalos relativos.
4. Antes de enviar cada lote se verifica **k-anonimato con k = 5**: cada combinación de edad, sexo, región y diagnóstico debe corresponder al menos a 5 pacientes; si no, se generaliza más (por ejemplo, edad en rangos) o se suprime el registro.
5. En la nube, cada rol tiene el mínimo acceso necesario (los científicos de datos solo leen `curated`; los médicos no acceden a datos crudos), cada acceso queda auditado y la retención se aplica automáticamente.

**Suposiciones.**
- **E2-a.** Existe base legal para el uso secundario de los datos: autorización de los pacientes o aprobación de un comité de ética. *Implicación:* es un prerrequisito para iniciar el proyecto, no una tarea del pipeline.
- **E2-b.** En las enfermedades huérfanas, con pocos pacientes por región, el riesgo de re-identificación es alto. *Implicación:* en esos casos la generalización es más agresiva, aunque se pierda detalle.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Seudonimizar con HMAC en lugar de borrar el identificador | Permite unir la predicción con la confirmación posterior, base del reentrenamiento, sin que el equipo de ML pueda re-identificar al paciente. | Borrar el identificador. |
| Python (`hmac`, pandas) y pycanon para verificar k-anonimato | Los datos son estructurados (S2): las reglas son explícitas, se prueban con pytest y corren en el mismo contenedor de extracción. | Microsoft Presidio: orientado a texto libre. ARX: herramienta en Java con interfaz gráfica, difícil de automatizar. |
| AWS IAM, políticas de S3, AWS CloudTrail y reglas de ciclo de vida de S3 | Permisos mínimos, auditoría y retención incluidos en AWS, suficientes para un equipo de 3 personas. | AWS Lake Formation: permisos por fila y columna innecesarios con datos ya seudonimizados. |

#### E3. Validación y calidad de datos

**Objetivo.** Aislar los datos inválidos, incompletos o inconsistentes antes de que lleguen al entrenamiento o al monitoreo.

**Proceso.**
1. Cada lote se valida contra un **esquema** que define tipo, rango y obligatoriedad de cada variable (por ejemplo, temperatura entre 30 y 45 °C, dolor entre 0 y 10, códigos CIE-10 y HPO válidos).
2. Los registros inválidos pasan a la zona `quarantine` con el motivo del rechazo; los válidos, sin duplicados, pasan a `curated`.
3. Si se rechaza más del **5 %** de un lote, el lote completo se retiene y se notifica al equipo: un porcentaje alto suele indicar un cambio en el sistema de origen, no errores aislados.
4. Cada lote produce un reporte de calidad (nulos, rechazos por regla, registros por hospital) que alimenta el monitoreo (E10).

**Suposiciones.**
- **E3-a.** Los rangos se definen con los médicos validadores y cubren todos los valores fisiológicamente posibles. *Implicación:* un valor extremo pero posible (42 °C) se acepta; uno imposible (60 °C) se rechaza.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Pandera para definir y aplicar el esquema | Esquemas en Python junto al código, probados con pytest, sin servidor. | Great Expectations: su configuración y curva de aprendizaje no se justifican para unas 20 variables y 3 personas. |
| El mismo esquema valida los datos de entrenamiento y las peticiones al modelo (E9) | El modelo nunca recibe en producción un dato que habría sido rechazado en entrenamiento. El prototipo ya aplica este principio a menor escala. | Validar solo en entrenamiento. |
| Cuarentena en lugar de descarte | Permite analizar la causa del error (E10) y reprocesar los registros corregibles. | Descartar los registros inválidos. |

#### E4. Ingeniería de características y versionamiento

**Objetivo.** Calcular las variables del modelo exactamente igual en entrenamiento y en producción, y versionar cada conjunto de entrenamiento.

**Proceso.**
1. Las transformaciones (unidades, normalización, tratamiento de nulos y codificación de síntomas con términos HPO) se implementan en un **paquete de Python de características**, con pruebas unitarias. Las variables son: signos vitales, duración y severidad de los síntomas, biomarcadores, edad, sexo, zona y presencia de cada síntoma.
2. El paquete se aplica sobre `curated` para producir el conjunto de entrenamiento en Parquet.
3. **DVC** guarda el conjunto en S3 y deja en Git su huella (*hash*), que queda asociada a cada entrenamiento (E5) y a cada modelo (E7).
4. El servicio de inferencia (E9) usa la misma versión del paquete para transformar las peticiones del médico.

**Suposiciones.**
- **E4-a.** En la consulta, todas las variables las aporta el médico; el modelo no necesita el historial del paciente para predecir. *Implicación:* no se requiere un almacén de características en línea.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Paquete de características compartido (pandas, scikit-learn `Pipeline`) | Evita el *training-serving skew* sin operar un servicio adicional. | Feature Store (Feast, SageMaker Feature Store): resuelve el acceso en línea a características históricas y el trabajo de varios equipos; ninguno aplica aquí (E4-a, S3). |
| Codificar los síntomas con la ontología HPO | Es el mismo lenguaje de los perfiles de Orphanet, lo que permite buscar enfermedades raras por similitud (E5). | Códigos propios de cada hospital: impiden comparar entre hospitales y con Orphanet. |
| DVC con almacenamiento en S3 | Responde "¿con qué datos exactos se entrenó este modelo?" (S4) y vincula cada versión de datos con el commit que la produjo. | Versionado de objetos de S3 por sí solo: no vincula los datos con el código. |

### Fase de Desarrollo

#### E5. Entrenamiento y experimentación

**Objetivo.** Entrenar un modelo que clasifique el estado clínico con buen desempeño en las enfermedades comunes y que alerte sobre posibles enfermedades huérfanas a pesar de los pocos casos.

**Arquitectura del modelo.** Ningún algoritmo único resuelve bien los dos extremos, así que el modelo combina tres componentes, empaquetados como un solo artefacto:

| Componente | Qué resuelve | Técnica |
| :--- | :--- | :--- |
| **1. Clasificador de estado clínico** | Asigna uno de los 5 estados con su probabilidad. | LightGBM con pesos por clase y calibración isotónica de probabilidades. |
| **2. Buscador de enfermedades huérfanas** | Compara los síntomas HPO del paciente con los perfiles de cerca de 6.000 enfermedades raras de Orphanet. | Similitud del coseno, ponderando cada síntoma por su frecuencia en la enfermedad. No necesita casos de entrenamiento: funciona aunque una enfermedad tenga cero pacientes en la red. |
| **3. Detector de casos atípicos** | Identifica pacientes que no se parecen a los casos conocidos de enfermedades comunes. | Isolation Forest sobre las variables del clasificador. |

La **alerta de enfermedad huérfana** se activa si la similitud con alguna enfermedad rara supera un umbral, o si el paciente es atípico **y** el clasificador tiene baja confianza. La alerta sugiere al médico las 3 enfermedades raras más parecidas. Los umbrales se ajustan en validación para cumplir el Recall y la precisión de E0.

**Proceso.**
1. **Partición sin fuga de datos:** los últimos 3 meses se reservan como prueba (simulan pacientes futuros), y todas las consultas de un mismo paciente quedan en el mismo conjunto.
2. **Desbalance:** pesos por clase inversamente proporcionales a la frecuencia de cada estado.
3. **Hiperparámetros:** búsqueda bayesiana con un presupuesto fijo de 50 intentos, optimizando el F1 macro con la restricción de Recall de E0.
4. **Calibración** de probabilidades y **ajuste de umbrales** de la alerta en validación.
5. **Registro** de cada experimento: parámetros, métricas, *hash* de los datos (DVC), commit del código y artefactos (E7).

**Dónde y con qué recursos.** Los científicos de datos exploran en **SageMaker Studio** sin descargar datos a sus computadores. El entrenamiento corre como **SageMaker Training Job** en una instancia `ml.m5.4xlarge` (16 vCPU, 64 GB de RAM, sin GPU) con capacidad *spot*. Una ejecución completa (50 intentos de búsqueda más el entrenamiento final) se estima en 2 a 4 horas. El costo se detalla en la [sección 5](#5-infraestructura-cloud-y-costos).

**Suposiciones.**
- **E5-a.** Los perfiles de Orphanet describen bien cómo se presentan las enfermedades raras en la población de la red. *Implicación:* si una enfermedad se presenta distinto en Colombia, la similitud fallará; los casos confirmados (E11) permiten detectarlo y ajustar los umbrales.
- **E5-b.** Con decenas de casos por enfermedad huérfana, sus métricas tienen alta varianza. *Implicación:* se reportan con intervalos de confianza (*bootstrap*), y el *quality gate* usa el límite inferior del intervalo.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| LightGBM para el clasificador | Alto desempeño en datos tabulares, maneja nulos, entrena en minutos en CPU, pesa pocos megabytes y es compatible con SHAP. | XGBoost: desempeño similar, más lento en CPU. Redes neuronales: no superan a los árboles en datos tabulares de este tamaño y son menos explicables. |
| Similitud con perfiles HPO de Orphanet para las enfermedades huérfanas (NumPy / SciPy) | Usa conocimiento médico ya curado, corre en milisegundos en CPU y es fácil de explicar al médico ("estos síntomas coinciden con los de la enfermedad X"). | Redes prototípicas / *few-shot* (propuestas en la versión 1): requieren GPU, más casos y experiencia en *deep learning*. Base de datos vectorial: pensada para millones de vectores, no para unos 6.000 perfiles. |
| Pesos por clase para el desbalance | Simples y sin riesgo de introducir datos falsos. | SMOTE (propuesto en la versión 1): genera pacientes sintéticos con combinaciones de síntomas que pueden ser clínicamente imposibles. |
| scikit-learn (Isolation Forest, calibración, partición por grupos) y Optuna (hiperparámetros) | Librerías estándar, sin servidor; Optuna registra cada intento en MLflow. | Búsqueda en malla: más entrenamientos para el mismo resultado. SageMaker Automatic Model Tuning: costo y configuración adicionales. |
| SageMaker Training Jobs en CPU con capacidad *spot* | Se paga solo por la duración del entrenamiento, que ocurre pocas veces al mes; el código corre en una imagen Docker construida por CI/CD (E8). | Instancia EC2 permanente: costo fijo aunque no se entrene. GPU: innecesaria para estos algoritmos. |
| SageMaker Studio para experimentar | Acceso a los datos controlado por IAM, sin sacarlos del entorno (S4); las instancias se apagan por inactividad. | Notebooks en los computadores del equipo: los datos de salud saldrían del entorno controlado. |

#### E6. Evaluación y *quality gate*

**Objetivo.** Decidir con criterios objetivos y verificables si un modelo candidato (*challenger*) puede reemplazar al modelo en producción (*champion*).

**Proceso.**
1. Se calculan sobre el conjunto de prueba temporal el Recall y la precisión por estado, el F1 macro, la PR-AUC, la matriz de confusión, la calibración y las métricas de la alerta de enfermedad huérfana.
2. Se comparan con los umbrales de E0. Si cualquiera falla, el candidato se rechaza.
3. **Sesgo y equidad:** las mismas métricas se calculan por sexo, grupo de edad, zona y hospital. Si la diferencia de Recall entre subgrupos supera el umbral de E0, el candidato se rechaza.
4. ***Champion* vs. *challenger*:** el candidato debe cumplir todo lo anterior **y** no empeorar el Recall de `AGUDA`, `CRÓNICA` ni `TERMINAL` en más de 1 punto porcentual frente al modelo en producción.
5. **Explicabilidad:** se generan la importancia global de las variables y explicaciones SHAP para una muestra de casos, incluidos todos los errores en estados críticos.
6. **Validación clínica:** un médico validador revisa el reporte y confirma que las decisiones son coherentes con la semiología médica. Su aprobación queda registrada en el registro de modelos (E7). Si el candidato se rechaza, el reporte indica qué criterio falló.

**Suposiciones.**
- **E6-a.** Un médico validador puede revisar cada candidato en máximo una semana. *Implicación:* un modelo nuevo tarda días, no minutos, en llegar a producción; en salud, la seguridad pesa más que la velocidad.
- **E6-b.** Algunos subgrupos tienen pocos casos confirmados. *Implicación:* los subgrupos con menos de 30 casos se reportan, pero no bloquean la aprobación; se marcan para revisión manual.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| No empeorar los estados críticos frente al modelo actual | Un modelo con mejor F1 macro pero que omite más casos agudos sería un retroceso clínico. | Comparar solo una métrica global. |
| Equidad como criterio bloqueante, medida con Fairlearn | En salud, un modelo que funciona peor en zonas rurales profundiza una desigualdad existente. Fairlearn calcula cualquier métrica por subgrupo en pocas líneas. | Cálculo manual por subgrupo: más código propio que mantener. |
| SHAP para las explicaciones | Exacto y rápido en modelos de árboles; la misma explicación se muestra al médico en producción (E9). | LIME: explicaciones aproximadas e inestables entre ejecuciones, poco adecuadas para auditoría. |
| Aprobación del médico como último paso | Los criterios automáticos descartan rápido a los candidatos malos; el médico solo revisa los que ya pasaron, lo que hace viable su participación. | Aprobación humana de todos los experimentos. |

#### E7. Registro de modelos

**Objetivo.** Guardar cada modelo con lo necesario para reproducirlo, auditarlo, desplegarlo y revertirlo.

**Proceso.**
1. Cada candidato se registra como una nueva versión con el alias `challenger`. La versión guarda el artefacto del modelo (los tres componentes y el paquete de características), el *hash* de los datos, el commit del código, la imagen de entrenamiento, el reporte de evaluación y la aprobación del médico.
2. Al aprobarse, el alias `champion` pasa a la nueva versión y la anterior conserva el alias `anterior`. F3 (T1) escribe en S3 un archivo `champion.json` con la versión y la ruta del artefacto; el servicio lee ese archivo, no MLflow, así que servir el modelo no depende de que MLflow esté encendido.
3. **Reversión (*rollback*):** si el nuevo modelo falla en producción, basta con devolver `champion` a la versión `anterior` y actualizar `champion.json`; el servicio toma el cambio sin reconstruir nada (E9).

**Suposiciones.**
- **E7-a.** Se conservan todas las versiones que estuvieron en producción. *Implicación:* el almacenamiento crece, pero es mínimo (pocos megabytes por versión) y permite auditar cualquier predicción pasada (S4).

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Promover y revertir modelos con alias | El servicio siempre pide "el `champion`": promover o revertir es un cambio de metadatos, sin riesgo de copiar el archivo equivocado. | Copiar archivos de modelo entre entornos. |
| MLflow gestionado en Amazon SageMaker (experimentos y registro de modelos), encendido solo en horario laboral y durante F3 | Estándar abierto, integrado con IAM y S3, sin servidor que mantener. Si se cambia de proveedor, los modelos siguen en un formato abierto. Se cobra por hora encendido; apagarlo fuera de uso reduce su costo a un tercio (sección 5). | MLflow en una instancia EC2 propia: carga de mantenimiento. SageMaker Model Registry: separado de los experimentos de MLflow, obligaría a usar dos herramientas. Weights & Biases: servicio externo de pago, con metadatos de salud fuera de AWS. |

### Fase de Despliegue

#### E8. CI/CD

**Objetivo.** Probar automáticamente todo cambio de código o infraestructura antes de integrarlo, y llevarlo a producción de forma repetible, revisada y reversible.

Un único repositorio contiene el paquete de características, el entrenamiento, el servicio, los procesos batch, la definición de los flujos (T1), la infraestructura (Terraform) y los criterios (E0).

**CI, CD y CT son tres ciclos distintos.** CI prueba cada cambio de código; CD lo lleva a producción; CT produce y promueve **modelos** (E11). El modelo **no** viaja dentro de la imagen Docker: el servicio carga el `champion` que indica `champion.json` (E7). Así, un modelo nuevo se despliega sin reconstruir la imagen, y un cambio de código no obliga a reentrenar.

**Proceso.**
- **En cada *pull request* (CI):** análisis estático con *ruff*; pruebas unitarias con pytest (características, esquemas, componentes del modelo y API); prueba de integración que entrena un modelo pequeño con datos sintéticos y lo consulta a través del contenedor del servicio; construcción de imágenes y `terraform plan`, publicado como comentario. Para integrar se requiere que todo pase y la aprobación de otro integrante; los cambios en los criterios requieren además un médico validador.
- **En cada integración a `main` (CD):** las imágenes se publican en Amazon ECR, que las analiza en busca de vulnerabilidades; se despliega en ***staging*** y se ejecutan pruebas de humo (un caso conocido por cada estado); tras una **aprobación manual**, se despliega en producción de forma gradual, con reversión automática si las nuevas tareas no pasan las verificaciones de salud.

El prototipo ya implementa una versión reducida de ambos flujos (ver [`docs/servicio-docker.md`](docs/servicio-docker.md)).

**Suposiciones.**
- **E8-a.** *Staging* replica la configuración de producción a menor escala y usa **solo datos sintéticos**. *Implicación:* suma costo de infraestructura, pero evita exponer datos de salud en un ambiente de pruebas.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| GitHub Actions para CI/CD | El equipo ya lo usa en el prototipo; integrado con los *pull requests*, sin servidores propios. | Jenkins: requiere operar un servidor. AWS CodePipeline: sacaría el flujo de revisión de GitHub. |
| Amazon ECR para las imágenes de producción | Privado, en la misma región, con permisos de IAM y análisis de vulnerabilidades. | GitHub Packages (usado en el prototipo): suficiente para una demostración pública, pero con permisos fuera de IAM. |
| Terraform para la infraestructura (estado en S3) | Infraestructura declarativa, revisable con `plan` en cada *pull request* y reproducible para *staging* y producción. | AWS CloudFormation: más verboso y exclusivo de AWS. AWS CDK: programar la infraestructura la hace más difícil de revisar. Consola manual: no reproducible ni auditable. |
| Autenticación OIDC entre GitHub Actions y AWS | Credenciales temporales por ejecución, sin llaves guardadas en GitHub. | Llaves de acceso de larga duración: riesgo de filtración. |
| Aprobación manual antes de producción (GitHub Environments) | En un sistema clínico, un error en producción afecta pacientes; queda registro de quién aprobó cada despliegue. | Despliegue automático a producción. |

#### E9. Despliegue y consumo del modelo

**Objetivo.** Entregar la predicción al médico en menos de 1 segundo durante la consulta, tanto desde la nube como desde un computador sin conexión estable.

**Una sola imagen, dos modos.** El servicio es una API REST en Flask, evolución directa del prototipo, empaquetada en **una única imagen Docker**. La imagen no contiene el modelo: al arrancar descarga de S3 el `champion` que indica `champion.json` (E7). Ambos modos usan el mismo paquete de características (E4) y el mismo esquema de validación de las peticiones (E3).

| | **Modo nube (por defecto)** | **Modo local** |
| :--- | :--- | :--- |
| **Para quién** | Hospitales y consultorios con conexión estable; sistemas de historia clínica que se integren por API. | Consultorios rurales con conectividad intermitente (S7). |
| **Dónde corre** | AWS `sa-east-1` (São Paulo, la región más cercana a Colombia): ECS Fargate, 2 tareas (1 vCPU y 2 GB cada una) en 2 zonas de disponibilidad, detrás de un Application Load Balancer con HTTPS. Escala hasta 4 tareas por uso de CPU. | El computador del consultorio (alrededor de 4 GB de RAM, sin GPU) con Docker; el área de TI del hospital la instala una vez. |
| **Acceso** | Médicos con usuario y contraseña (Amazon Cognito); sistemas externos con credenciales de cliente OAuth. AWS WAF filtra el tráfico malicioso. | Solo desde el mismo computador (`localhost`). |
| **Actualización del modelo** | Al promover un nuevo `champion`, F3 (T1) fuerza un nuevo despliegue de ECS: arrancan tareas con el nuevo modelo y se retiran las anteriores sin cortar el servicio. | Al haber conexión, revisa una vez al día `champion.json` y descarga el modelo si cambió, a través de la API de la nube con el usuario del médico (sin credenciales de AWS en el computador); sin conexión sigue con el último modelo descargado. |
| **Registro de predicciones** | Cada predicción (sin identificadores del paciente) se escribe en CloudWatch Logs con la versión del modelo; F2 la lleva a S3 para el monitoreo (E10). | Se guarda en un archivo local, como el prototipo, y se sincroniza a S3 cuando vuelve la conexión. |

**Respuesta de la API (`POST /predecir`).** Estado clínico con la probabilidad de cada estado, nivel de confianza, alerta de enfermedad huérfana con las 3 enfermedades más parecidas, los 3 factores que más pesaron (SHAP) y la versión del modelo. Si la petición no cumple el esquema, se responde con error y no se predice. El contrato de la API se documenta en un archivo OpenAPI versionado con el código, para que los hospitales integren sus sistemas.

**Suposiciones.**
- **E9-a.** El formulario y la API no reciben nombre ni documento del paciente; la petición solo trae el seudónimo del paciente (E2), calculado en el hospital, que permite unir la predicción con su diagnóstico confirmado (E11). *Implicación:* el servicio nunca maneja datos que identifiquen directamente al paciente (S4).
- **E9-b.** Un consultorio puede pasar días sin conexión. *Implicación:* el modelo local puede quedar desactualizado; la interfaz muestra la fecha del modelo en uso y avisa si tiene más de 30 días.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Flask con Gunicorn | Continuidad con el prototipo que el equipo ya construyó y probó; con pocas predicciones por segundo, su desempeño sobra. Gunicorn reemplaza el servidor de desarrollo de Flask. | FastAPI: documentación OpenAPI automática, pero obligaría a reescribir el servicio sin una ganancia que lo justifique a esta escala. |
| Una sola imagen para los dos modos | Se prueba y se mantiene un solo artefacto; el médico obtiene la misma predicción en la nube y en local (S7). | Un ejecutable o aplicación de escritorio aparte para el modo local: doble código y doble validación. |
| ECS Fargate para el servicio en la nube | Contenedores sin servidores que administrar, con la misma tecnología de los procesos batch (T1). | Amazon EKS: Kubernetes es sobredimensionado para un servicio de 2 a 4 tareas. Endpoints de SageMaker: más costosos para un servicio siempre activo, y solo exponen la ruta de inferencia, así que el formulario web necesitaría otro servicio. AWS Lambda: arranques en frío que comprometen la latencia de 1 segundo con un modelo cargado en memoria. |
| Amazon Cognito y AWS WAF | Autenticación y protección gestionadas, integradas con el balanceador, sin código propio de seguridad. | Usuarios y contraseñas gestionados por la aplicación: riesgo de seguridad y más código que mantener. |
| Docker en el modo local | Es la misma imagen de producción. Rancher Desktop o Podman sirven como alternativa sin costo si la licencia de Docker Desktop no aplica para la institución. | Instalar Python y dependencias en cada computador: difícil de mantener igual en todos los consultorios. |

### Fase de Monitoreo y Mejora Continua

#### E10. Monitoreo

**Objetivo.** Detectar a tiempo que el servicio falla, que los datos cambiaron o que el modelo perdió desempeño, y saber qué hacer en cada caso.

**Qué se vigila.** Cuatro capas, de la más inmediata a la más tardía:

| Capa | Señales | Umbral → acción |
| :--- | :--- | :--- |
| **1. Servicio** | Latencia p95, errores 5xx, disponibilidad, CPU y memoria. | Latencia p95 mayor a 1 s o errores por encima del 1 % → alerta inmediata al equipo. |
| **2. Calidad de las entradas** | Nulos, valores fuera de rango y peticiones rechazadas por el esquema (E3), por hospital. | Rechazos por encima del 5 % en un hospital → alerta (posible cambio en su sistema de origen). |
| **3. *Drift* de datos y de predicciones** | Variables numéricas: Kolmogorov-Smirnov y distancia de Wasserstein. Variables categóricas y síntomas HPO: divergencia de Jensen-Shannon. Además, la distribución de los estados predichos, la confianza media y la tasa de alertas de enfermedad huérfana. Todo se compara con los datos de entrenamiento del `champion`. | *Drift* en al menos el 30 % de las variables, o en una variable crítica (temperatura, biomarcadores) → alerta y evaluación de reentrenamiento (E11). |
| **4. Desempeño real y equidad** | Recall por estado y diferencia de Recall entre subgrupos (Fairlearn), calculados con los diagnósticos confirmados a medida que llegan (S5). | Por debajo de los umbrales de E0 → reentrenamiento o *rollback* a la versión `anterior` (E7). |

Las capas 1 y 2 se miden en tiempo real; la 3, cada día en el flujo F2 (T1); la 4, cada mes, porque depende de las etiquetas confirmadas.

**Tipos de *concept drift*.** La relación entre síntomas y estado clínico también cambia. Cada tipo se detecta de forma distinta:

| Tipo | Ejemplo en este dominio | Cómo se detecta |
| :--- | :--- | :--- |
| **Súbito** | Un brote epidémico o un cambio en el protocolo de laboratorio. | Salto en la distribución de predicciones o de una variable de un día a otro. |
| **Gradual / incremental** | Envejecimiento de la población atendida o nuevos tratamientos. | Tendencia sostenida en la comparación semanal, aunque ningún día supere el umbral. |
| **Recurrente** | Temporadas de lluvias y picos de dengue. | Se compara también contra la misma temporada del año anterior, para no reentrenar por un patrón que ya se conoce. |

**Análisis de causa raíz.** Ante una alerta, el equipo sigue una guía corta en este orden:
1. **¿Infraestructura?** Revisar errores y latencia del servicio. Si hay fallas, se atiende como incidente técnico.
2. **¿Datos de un hospital?** Si el *drift* o los rechazos se concentran en un solo hospital, lo más probable es un cambio en su sistema de origen; se contacta al hospital antes de tocar el modelo.
3. **¿Modelo?** Si el cambio aparece en toda la red, se evalúa reentrenar (E11). Si el desempeño real cae por debajo de E0, se revierte primero a la versión `anterior` y luego se investiga.

**Dashboards por audiencia.**
- **Equipo técnico:** dashboard de CloudWatch con las capas 1 y 2.
- **Equipo de ML:** reporte diario de Evidently con el *drift* por variable (capa 3).
- **Médicos validadores:** reporte mensual de desempeño real y equidad por subgrupo (capa 4).

**Suposiciones.**
- **E10-a.** Una fracción de los casos recibe diagnóstico confirmado en un plazo de 1 a 3 meses. *Implicación:* el desempeño real se mide con retraso; mientras tanto, las capas 2 y 3 son la alerta temprana.
- **E10-b.** Los umbrales de alerta iniciales son una propuesta. *Implicación:* se ajustan tras los primeros meses para evitar la fatiga por falsas alarmas, y se guardan junto a los criterios de E0.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Evidently AI para *drift* y calidad de datos | Librería abierta que ya implementa Kolmogorov-Smirnov, Wasserstein y Jensen-Shannon, y genera reportes HTML. Corre dentro del flujo F2, sin servidor. | SageMaker Model Monitor: pensado para endpoints de SageMaker, que este pipeline no usa (E9). Arize o WhyLabs: servicios externos de pago, con datos de salud fuera de AWS. |
| Amazon CloudWatch para el servicio, las métricas y las alarmas | Ya recoge los registros y métricas de ECS y del balanceador, sin componentes adicionales. | Prometheus y Grafana: habría que operarlos y mantenerlos. |
| Amazon SNS para los avisos | El mismo canal de T1 (correo y chat) para todas las alertas. | Un sistema de guardias como PagerDuty: innecesario para un servicio de apoyo al diagnóstico (S1) con un equipo de 3 personas. |
| Comparar contra la misma temporada del año anterior | Evita reentrenamientos innecesarios por patrones estacionales conocidos. | Comparar solo contra el entrenamiento: confundiría la estacionalidad con *drift*. |

#### E11. Retroalimentación y reentrenamiento

**Objetivo.** Convertir lo que pasa después de cada predicción en datos útiles, y reentrenar solo cuando haga falta, con los mismos controles de un modelo nuevo.

**Proceso.**
1. **Respuesta del médico:** al ver la predicción, el médico puede marcarla como "de acuerdo", "en desacuerdo" o "pendiente", en el formulario o por la API. Es opcional y toma un clic.
2. **Diagnóstico confirmado:** el código CIE-10 y el estado final llegan después en los lotes del hospital (E1). En la zona `curated` se unen con la predicción mediante el identificador seudonimizado del paciente (E2).
3. **Alertas de enfermedad huérfana:** cada alerta confirmada o descartada se revisa aparte, porque con decenas de casos por enfermedad cada confirmación cuenta. Sirve para ajustar los umbrales de la alerta (E5).
4. **Reentrenamiento:** cuando se cumple un disparador, el flujo F3 (T1) entrena con **todos** los datos acumulados, no solo con los nuevos. El candidato pasa por el mismo *quality gate* (E6) y la misma aprobación médica, y reemplaza al `champion` solo si lo supera (E7).

**Disparadores del reentrenamiento (*continuous training*).** Basta con que se cumpla uno:

| Disparador | Condición |
| :--- | :--- |
| **Horario** | Una vez al mes. |
| ***Drift*** | Alerta de la capa 3 (E10) que el análisis de causa raíz atribuye al modelo, no a un hospital. |
| **Etiquetas nuevas** | Al menos 5.000 diagnósticos confirmados nuevos, o al menos 10 casos de enfermedad huérfana confirmados. |
| **Desempeño** | Capa 4 por debajo de los umbrales de E0. Antes de reentrenar se revierte a la versión `anterior`. |

**Suposiciones.**
- **E11-a.** Las respuestas del médico están sesgadas: no siempre responde, y tiende a hacerlo cuando no está de acuerdo. *Implicación:* se usan para el monitoreo y para priorizar revisiones, **no como etiquetas de entrenamiento**; solo entrenan los diagnósticos confirmados.
- **E11-b.** Si los médicos confían en el modelo, sus diagnósticos pueden parecerse a lo que predijo (ciclo de retroalimentación). *Implicación:* cada mes los médicos validadores auditan una muestra aleatoria de casos confirmados, y se vigila si la tasa de acuerdo con el modelo sube sin que mejore el desempeño real.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Guardar las confirmaciones en S3 y versionarlas con DVC | Mismo almacenamiento y versionamiento del resto de los datos (E1, E4), sin componentes nuevos. | Una base de datos aparte para la retroalimentación: otro componente que mantener y asegurar. |
| Reentrenar por disparadores | El reentrenamiento ocurre solo cuando hay razones, y cada modelo nuevo se evalúa y aprueba antes de llegar al médico. | Aprendizaje en línea: actualizaría el modelo sin evaluación ni aprobación, inaceptable en salud (S1, S4). |
| Tomar las etiquetas del diagnóstico confirmado en la historia clínica | La etiqueta ya existe y la registra el médico tratante. | Herramientas de etiquetado como Label Studio: duplicarían un trabajo que la historia clínica ya resuelve. |

### Proceso Transversal

#### T1. Orquestación

**Objetivo.** Ejecutar sin intervención manual los procesos recurrentes del pipeline: dispararlos a tiempo, encadenar sus pasos, reintentar los que fallen y avisar cuando algo no se pueda recuperar.

El pipeline usa dos modos de procesamiento, ninguno de *streaming*: **batch** para ingesta, validación, monitoreo y entrenamiento (coordinados aquí), y **en línea** para la inferencia durante la consulta (E9), que no pasa por el orquestador.

| Flujo | Disparador | Pasos |
| :--- | :--- | :--- |
| **F1. Validación de lotes** | Llegada de un archivo a `landing` en S3. | Validar → mover a `curated` o `quarantine` → reporte de calidad → notificar si se retiene el lote (E3). |
| **F2. Monitoreo diario** | Todos los días a las 6:00. | Calcular *drift* y calidad del día anterior → publicar métricas → alertar si se superan umbrales (E10). |
| **F3. Reentrenamiento** | Horario mensual, alerta de *drift* o acumulación de casos confirmados (E11). | Construir y versionar datos → entrenar → evaluar → registrar `challenger` → **esperar la aprobación del médico** → promover a `champion` (E4–E7). |
| **F4. Fuentes externas** | Trimestral (SIVIGILA) y semestral (Orphadata). | Descargar → seudonimizar o actualizar perfiles → validar (E1, E3). |

**Proceso.** EventBridge dispara cada flujo por evento o por horario. Step Functions ejecuta los pasos: los procesos batch corren como tareas de ECS Fargate y el entrenamiento como SageMaker Training Job. Cada paso se reintenta hasta 3 veces ante fallas transitorias; si falla definitivamente, SNS avisa al equipo por correo y chat. En F3, Step Functions pausa la ejecución hasta que el médico validador aprueba o rechaza el candidato. Los flujos se definen como código y se despliegan con CI/CD (E8).

**Suposiciones.**
- **T1-a.** El número de flujos es bajo (4) y cambia poco. *Implicación:* no se necesita un orquestador para que muchos equipos administren cientos de flujos.

**Decisiones tecnológicas.**

| Decisión | Justificación | Descartado |
| :--- | :--- | :--- |
| Amazon EventBridge para disparar los flujos | Sin servidor e integrado con S3, CloudWatch y Step Functions. | *Cron* de GitHub Actions: sus horarios pueden retrasarse, se desactivan tras 60 días sin actividad en repositorios públicos y mezclan CI/CD con la operación del sistema. |
| AWS Step Functions para encadenar los pasos | Reintentos, manejo de errores, espera de la aprobación del médico y visualización de cada ejecución, sin servidor y con costo de pocos dólares al mes. | Solo EventBridge: flujo disperso en reglas sueltas, sin reintentos ni visibilidad. SageMaker Pipelines: solo cubre F3 y obligaría a operar un segundo orquestador. Prefect o Dagster: requieren operar su servidor o pagar su servicio. |
| Amazon ECS Fargate para los procesos batch | Sin límite de duración ni servidores, con las mismas imágenes de CI/CD. | AWS Lambda: su límite de 15 minutos y 10 GB de memoria es un riesgo para procesar millones de registros. |
| No usar Apache Airflow | Amazon MWAA tiene un costo fijo de cientos de dólares al mes aunque no corra ningún flujo, y la versión autogestionada exige mantener varios servidores. Para 4 flujos y 3 personas es sobredimensionado. | Airflow sería la opción adecuada con decenas de flujos, varios equipos, o partes del pipeline en la infraestructura de los hospitales o en otra nube. |

---

## 5. Infraestructura Cloud y Costos

Toda la infraestructura corre en **AWS, región `sa-east-1` (São Paulo)**, la más cercana a Colombia, se define con Terraform (E8) y se duplica a menor escala para *staging*. El modo local solo requiere Docker en el computador del consultorio.

**Contenedores.** Tres imágenes Docker, construidas por CI/CD y guardadas en Amazon ECR:

| Imagen | Contenido | Dónde corre |
| :--- | :--- | :--- |
| `servicio` | API Flask, paquete de características y esquema de validación. | ECS Fargate (nube) y Docker en el consultorio (local). |
| `batch` | Validación, monitoreo con Evidently y descarga de fuentes externas. | Tareas de ECS Fargate de los flujos F1, F2 y F4. |
| `entrenamiento` | Entrenamiento, evaluación y registro del modelo. | SageMaker Training Jobs (F3). |

**Costo mensual estimado.** Son órdenes de magnitud en USD para la carga de la [sección 1.2](#12-problema-cuantificado); antes de implementar se confirman con la AWS Pricing Calculator. Los precios en São Paulo son entre 30 % y 50 % más altos que en las regiones de Estados Unidos.

| Componente | Tamaño | USD / mes (aproximado) |
| :--- | :--- | ---: |
| Servicio en producción (ECS Fargate) | 2 tareas de 1 vCPU y 2 GB, 24/7; hasta 4 en picos | 100 |
| *Staging* (ECS Fargate) | 1 tarea, solo en horario laboral | 20 |
| Application Load Balancer | Producción y *staging* | 50 |
| NAT Gateway | 1, para que las tareas en subredes privadas salgan a internet | 50 |
| AWS WAF y Amazon Cognito | Alrededor de 300 médicos; Cognito no cobra a esta escala | 15 |
| SageMaker Training Jobs (*spot*) | 1 a 3 ejecuciones de 2–4 h en `ml.m5.4xlarge` | 20 |
| SageMaker Studio | 3 personas; las instancias se apagan por inactividad | 40 |
| MLflow gestionado | Servidor más pequeño, encendido solo en horario laboral y durante F3 | 150 |
| S3, KMS, ECR, CloudWatch, Step Functions, EventBridge, SNS y tareas batch | Pocos cientos de GB; flujos cortos y diarios | 50 |
| **Total** | | **Alrededor de 500** |

**Cómo se controla el costo.** El entrenamiento usa capacidad *spot* y solo corre cuando hay un disparador (E11); *staging*, MLflow y Studio se apagan fuera de uso; no hay componentes con costo fijo alto, como un clúster de Kubernetes, Spark o Airflow gestionado. Si MLflow quedara encendido 24/7, el total subiría a unos USD 800. El modo local no tiene costo de nube.

---

## 6. Prototipo Implementado

El repositorio incluye un prototipo funcional del modo local, documentado en [`docs/servicio-docker.md`](docs/servicio-docker.md). Sirve de punto de partida para el servicio de E9.

| Ya demuestra | Todavía es propuesta |
| :--- | :--- |
| Servicio Flask en Docker con los 5 estados clínicos, formulario web y API REST. | Un modelo entrenado: el prototipo usa reglas fijas, no LightGBM ni la similitud con Orphanet. |
| Validación de las entradas y registro de cada predicción. | Infraestructura en AWS, monitoreo y reentrenamiento. |
| Pruebas con pytest y CI/CD con GitHub Actions. | Publicación de la imagen en Amazon ECR: el prototipo la publica en GitHub Container Registry. |
