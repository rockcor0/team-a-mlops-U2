# Pipeline de MLOps para Diagnóstico Clínico de Enfermedades Comunes y Huérfanas (Versión 2)

**Asignatura:** Electiva III — MLOps Engineering (Maestría en Inteligencia Artificial Aplicada)  

**Integrantes:**
- David Valencia – davidvalenciaj@gmail.com
- Alonso Arbeláez – alonsoarbelaez@gmail.com
- Ricardo Delgado – ridel007@gmail.com

---

Este repositorio contiene la reestructuración de la propuesta de pipeline de MLOps presentada en la semana 1 del curso, actualizada con lo aprendido a lo largo de las unidades.

| Documento | Contenido |
| :--- | :--- |
| Este `README.md` | Propuesta completa del pipeline (versión 2): suposiciones, etapas, tecnologías justificadas y diagrama general. |
| [`CHANGELOG.md`](CHANGELOG.md) | Cambios entre la propuesta original y la versión 2. |
| [`propuesta-v1/`](propuesta-v1/) | Propuesta original de la semana 1, sin modificaciones. |
| [`docs/servicio-docker.md`](docs/servicio-docker.md) | Prototipo implementado: servicio clínico en Docker con CI/CD (cómo construirlo, correrlo y consultarlo). |

---

## 1. Problema y Alcance

### 1.1 Problema

En medicina existe abundante información de pacientes para las **enfermedades comunes**, pero muy poca para las **enfermedades huérfanas** (raras). Se requiere un modelo que, a partir de los síntomas y datos clínicos de un paciente, estime si es posible que sufra alguna enfermedad, y que funcione en ambos extremos: con muchos datos y con muy pocos.

El reto central no es solo entrenar un modelo, sino sostenerlo en producción: los datos de las enfermedades huérfanas crecen lentamente, las etiquetas confirmadas llegan tarde y un error de omisión (decirle `NO ENFERMO` a un paciente enfermo) tiene un costo clínico alto.

### 1.2 Problema cuantificado

Las cifras siguientes son estimaciones de diseño (ver [Suposiciones Globales](#2-suposiciones-globales)). Definen el tamaño de la solución y, con ello, qué tecnologías se justifican y cuáles serían sobreingeniería.

| Dimensión | Valor estimado | Consecuencia para el diseño |
| :--- | :--- | :--- |
| **Usuarios** | Red de ~10 hospitales / IPS en Colombia y ~300 médicos, incluidos consultorios rurales con conectividad intermitente. | Se necesitan dos modos de uso: servicio en la nube y ejecución local en el consultorio. |
| **Datos históricos de enfermedades comunes** | ~1 a 2 millones de consultas anonimizadas. | Caben en una sola máquina; no se requiere procesamiento distribuido. |
| **Datos históricos de enfermedades huérfanas** | Decenas a cientos de casos confirmados por enfermedad, provenientes de la red y del registro nacional (SIVIGILA). Orphanet aporta perfiles de síntomas por enfermedad, no registros de pacientes. | Un clasificador supervisado convencional no basta; se requieren técnicas para pocos datos. |
| **Carga en producción** | Hasta ~5.000 predicciones diarias. | Volumen bajo: un servicio con pocas réplicas es suficiente. |
| **Latencia** | Menos de 1 segundo por paciente, durante la consulta. | Inferencia en línea petición-respuesta (API REST); no se requiere *streaming*. |

### 1.3 Salida del modelo

Para cada paciente el sistema entrega:

1. **Estado clínico**: `NO ENFERMO`, `ENFERMEDAD LEVE`, `ENFERMEDAD AGUDA`, `ENFERMEDAD CRÓNICA` o `ENFERMEDAD TERMINAL` (los mismos 5 estados del [prototipo implementado](docs/servicio-docker.md)).
2. **Alerta de posible enfermedad huérfana**, cuando el cuadro del paciente se parece al perfil de una enfermedad rara o se aleja de los casos conocidos.
3. **Nivel de confianza** de la predicción.
4. **Explicación**: las variables que más pesaron en el resultado (valores SHAP), para que el médico pueda contrastarla con su criterio.

### 1.4 Alcance

| Dentro del alcance (versión 2) | Fuera del alcance (evolución futura) |
| :--- | :--- |
| Datos clínicos estructurados: signos vitales, síntomas codificados, resultados de laboratorio, edad, sexo y antecedentes. | Texto libre de las notas clínicas (NLP), imágenes diagnósticas y datos genómicos. |
| Predicción en línea durante la consulta, en la nube o en el computador local del médico. | Integración automática con todos los sistemas de historia clínica de la red. |
| Monitoreo, reentrenamiento y retroalimentación del médico. | Decisiones clínicas automáticas sin intervención del médico. |

---

## 2. Suposiciones Globales

El problema planteado es abierto. Estas suposiciones aplican a todo el pipeline; cada etapa agrega las suyas en la sección [Etapas del Pipeline](#4-etapas-del-pipeline). Se identifican con un código (S1, S2, …) para referenciarlas desde el resto del documento.

| ID | Suposición | Implicación en el pipeline |
| :--- | :--- | :--- |
| **S1** | El sistema es una herramienta de **apoyo al diagnóstico**: el médico toma siempre la decisión final. | No hay decisiones automáticas sobre el paciente. Cada predicción se registra con su versión de modelo para auditoría, y la interfaz muestra la confianza y la explicación, no solo el estado. |
| **S2** | Los datos de entrada son **tabulares y estructurados** (signos vitales, síntomas codificados, laboratorio). El texto libre queda fuera de esta versión. | Los modelos basados en árboles de decisión son suficientes para las enfermedades comunes. No se requiere infraestructura de NLP ni GPU para el entrenamiento principal. |
| **S3** | El **equipo es pequeño**: 3 personas de ML / datos, con apoyo de 1 o 2 médicos validadores. | Se prefieren servicios gestionados y un número reducido de herramientas que el equipo pueda operar. Cada tecnología adicional debe justificar su costo de mantenimiento. |
| **S4** | Aplica la regulación colombiana: los datos de salud son **datos sensibles** según la Ley 1581 de 2012 (Habeas Data), y el sistema podría clasificarse como **software dispositivo médico** ante el INVIMA. | La anonimización es obligatoria antes de que los datos lleguen al entorno de entrenamiento. Debe existir trazabilidad completa entre cada versión del modelo, los datos con que se entrenó y las predicciones que emitió. |
| **S5** | Las **etiquetas reales llegan tarde**: el diagnóstico confirmado (laboratorio, panel genético, evolución) puede tardar semanas o meses. | El desempeño real del modelo (*concept drift*) no se puede medir en tiempo real. El monitoreo se apoya en señales indirectas: drift de las variables de entrada, distribución de las predicciones y nivel de confianza. |
| **S6** | La organización **tiene acceso a un proveedor de nube** y puede alojar los datos anonimizados en una región que cumpla la regulación. | El entrenamiento, el registro de modelos y el servicio centralizado se ejecutan en la nube. La elección del proveedor se justifica en la etapa de despliegue. |
| **S7** | El **modo local** se ejecuta en el computador de un consultorio: ~4 GB de RAM, sin GPU y con conectividad intermitente. | El modelo que se despliega localmente debe ser liviano y funcionar sin conexión. Por eso todos los componentes del modelo se eligen para correr en CPU y con poca memoria (ver E5), y el mismo modelo sirve para ambos modos. |

## 3. Diagrama General del Pipeline

> Pendiente.

## 4. Etapas del Pipeline

El pipeline sigue el ciclo de vida de Machine Learning: **diseño → datos → desarrollo → despliegue → monitoreo y mejora continua**, cerrando el ciclo con la retroalimentación del médico y el reentrenamiento. Dos procesos transversales (orquestación y seguridad) atraviesan todas las fases.

| Fase | Etapa | Propósito |
| :--- | :--- | :--- |
| **Diseño** | [E0. Requisitos y criterios de éxito](#e0-requisitos-y-criterios-de-éxito) | Definir qué significa que el modelo es "suficientemente bueno" para usarse con pacientes. |
| **Datos** | [E1. Ingesta de datos](#e1-ingesta-de-datos) | Traer los datos clínicos de sus fuentes al entorno del pipeline. |
| | [E2. Anonimización y gobierno de datos](#e2-anonimización-y-gobierno-de-datos) | Proteger la identidad del paciente y controlar quién accede a qué. |
| | [E3. Validación y calidad de datos](#e3-validación-y-calidad-de-datos) | Detener datos corruptos o incompletos antes de que lleguen al modelo. |
| | [E4. Ingeniería de características y versionamiento](#e4-ingeniería-de-características-y-versionamiento) | Construir las variables del modelo de forma idéntica en entrenamiento y en producción, y versionar los datos. |
| **Desarrollo** | [E5. Entrenamiento y experimentación](#e5-entrenamiento-y-experimentación) | Entrenar los modelos para enfermedades comunes y huérfanas. |
| | [E6. Evaluación y *quality gate*](#e6-evaluación-y-quality-gate) | Decidir con criterios objetivos si un modelo puede pasar a producción. |
| | [E7. Registro de modelos](#e7-registro-de-modelos) | Guardar cada modelo aprobado con su trazabilidad completa. |
| **Despliegue** | [E8. CI/CD](#e8-cicd) | Probar y empaquetar automáticamente el código y el modelo. |
| | [E9. Despliegue y *serving*](#e9-despliegue-y-serving) | Poner el modelo al alcance del médico, en la nube o en su computador. |
| **Monitoreo y mejora continua** | [E10. Monitoreo](#e10-monitoreo) | Detectar fallas de infraestructura, cambios en los datos y degradación del modelo. |
| | [E11. Retroalimentación del médico](#e11-retroalimentación-del-médico) | Convertir los diagnósticos confirmados en nuevas etiquetas. |
| | [E12. *Continuous Training*](#e12-continuous-training) | Reentrenar y reemplazar el modelo de forma controlada. |
| **Transversales** | [T1. Orquestación](#t1-orquestación) | Programar y encadenar las tareas automáticas del pipeline. |
| | [T2. Seguridad y cumplimiento normativo](#t2-seguridad-y-cumplimiento-normativo) | Garantizar privacidad, control de acceso y trazabilidad regulatoria. |

**Estructura de cada etapa.** Todas las etapas se documentan con la misma plantilla, para que ninguna quede sujeta a interpretación:

- **Objetivo:** qué resuelve la etapa.
- **Entradas → Salidas:** qué recibe y qué entrega a la etapa siguiente.
- **Proceso:** los pasos que se ejecutan.
- **Suposiciones:** las globales que aplican (S1–S7) y las propias de la etapa, con su implicación.
- **Decisiones y justificación:** qué se decidió y por qué.
- **Tecnologías:** qué herramienta se usa, por qué, y qué alternativas se descartaron.

### Fase de Diseño

#### E0. Requisitos y criterios de éxito

**Objetivo.** Fijar, antes de construir cualquier modelo, los criterios medibles que debe cumplir para usarse con pacientes. Sin esta etapa, el *quality gate* (E6) y las alertas de monitoreo (E10) no tendrían contra qué compararse.

**Entradas → Salidas.** Problema y suposiciones globales (secciones 1 y 2) → archivo de criterios versionado (`config/criterios.yaml`), que leen automáticamente E6 y E10.

**Proceso.**
1. El equipo de ML y los médicos validadores acuerdan las métricas y sus umbrales.
2. Los umbrales se registran en `config/criterios.yaml`, dentro del repositorio de código.
3. Cualquier cambio de umbral pasa por un *pull request* que debe aprobar un médico validador.

**Criterios iniciales.**

| Criterio | Umbral inicial | Razón |
| :--- | :--- | :--- |
| Recall de `ENFERMEDAD AGUDA`, `ENFERMEDAD CRÓNICA` y `ENFERMEDAD TERMINAL` | ≥ 0,90 por estado | Un falso negativo en estos estados es el error más costoso. |
| F1 macro de los 5 estados | ≥ 0,75 | Evita que el modelo sacrifique los estados poco frecuentes para mejorar los frecuentes. |
| Recall de la alerta de enfermedad huérfana | ≥ 0,80 | Con pocos casos, se prioriza no omitir una enfermedad rara. |
| Precisión de la alerta de enfermedad huérfana | ≥ 0,20 | Acota las falsas alarmas a un nivel que el médico tolera (1 de cada 5 alertas es correcta). |
| Calibración (error de calibración esperado, ECE) | ≤ 0,05 | El nivel de confianza mostrado al médico debe corresponder a la realidad. |
| Equidad: diferencia de Recall entre subgrupos (sexo, grupo de edad, zona urbana / rural) | ≤ 5 puntos porcentuales | El modelo no debe funcionar peor para un grupo de pacientes. |
| Latencia de inferencia (percentil 95) | < 1 s en nube, < 2 s en modo local | La predicción se usa durante la consulta. |
| Disponibilidad del servicio en nube | ≥ 99,5 % mensual | Los consultorios sin modo local dependen del servicio en nube. |

**Suposiciones.**
- Globales: S1 (apoyo al diagnóstico), S3 (equipo pequeño), S5 (etiquetas tardías).
- Propias:
  - **E0-a.** Los umbrales iniciales son una propuesta de diseño, no valores clínicamente validados. *Implicación:* deben revisarse con los médicos validadores después del primer ciclo de entrenamiento; por eso viven en un archivo versionado y no en el código.
  - **E0-b.** Las métricas se calculan sobre un conjunto de prueba con diagnósticos confirmados. *Implicación:* por S5, el conjunto de prueba se actualiza a medida que llegan confirmaciones (E11).

**Decisiones y justificación.**
- **No se usa la exactitud (*accuracy*) global como criterio.** Con un desbalance de clases extremo, un modelo que nunca predice enfermedades huérfanas puede tener una exactitud superior al 99 %.
- **Un solo archivo de criterios para E6 y E10.** Si el *quality gate* y el monitoreo leyeran umbrales distintos, un modelo podría aprobarse con un criterio y generar alertas con otro.

**Tecnologías.**

| Tecnología | Uso | Por qué | Alternativas descartadas |
| :--- | :--- | :--- | :--- |
| Archivo YAML en Git (GitHub) | Registro de criterios y umbrales. | Queda versionado junto al código, con historial de cambios y aprobación por *pull request*. Sin costo adicional. | Hoja de cálculo o documento compartido: no lo puede leer el pipeline automáticamente y pierde la trazabilidad de quién cambió qué. |

### Fase de Datos

#### E1. Ingesta de datos

**Objetivo.** Llevar los datos clínicos desde sus fuentes hasta el almacenamiento central del pipeline, de forma periódica, segura y sin intervención manual.

**Entradas → Salidas.** Registros de las fuentes clínicas → archivos Parquet seudonimizados en la zona `landing` de Amazon S3, particionados por fuente y fecha.

**Fuentes.**

| Fuente | Datos que aporta | Uso principal | Frecuencia |
| :--- | :--- | :--- | :--- |
| Historia clínica electrónica (HCE) de los hospitales de la red | Signos vitales, síntomas, diagnósticos (CIE-10), edad, sexo, antecedentes. | Enfermedades comunes y estados clínicos. | Diaria |
| Sistemas de laboratorio de la red | Resultados de laboratorio y biomarcadores. | Todas las predicciones. | Diaria |
| Registro nacional de enfermedades huérfanas (SIVIGILA / INS) | Casos confirmados de enfermedades huérfanas. | Ampliar los pocos casos de enfermedades huérfanas que tiene la red. | Trimestral, según el convenio de acceso |
| Orphanet / Orphadata y la ontología HPO | Perfil de síntomas típicos de cada enfermedad rara. | Búsqueda por similitud de enfermedades huérfanas (E5). No contiene pacientes. | Semestral (publicaciones de Orphadata) |
| Confirmaciones de los médicos (E11) | Diagnóstico confirmado de pacientes atendidos con el sistema. | Nuevas etiquetas para evaluación y reentrenamiento. | Diaria |

**Proceso.**
1. En cada hospital corre un **contenedor de extracción** programado (una vez al día, en la madrugada) que consulta la HCE y el laboratorio. Cuando el sistema del hospital ofrece una interfaz HL7 FHIR, se usa esa interfaz; si no, se usa una exportación a CSV acordada con el hospital.
2. El mismo contenedor aplica la **seudonimización en origen** (E2) antes de que cualquier dato salga del hospital.
3. Los datos seudonimizados se convierten a Parquet y se suben por HTTPS a la zona `landing` de S3, cifrados con una llave de AWS KMS.
4. Las fuentes externas (SIVIGILA, Orphadata) se cargan con un proceso separado en la nube, con la periodicidad indicada.
5. Al terminar cada carga se dispara la validación de datos (E3).

**Suposiciones.**
- Globales: S2 (datos tabulares), S4 (regulación), S6 (acceso a la nube).
- Propias:
  - **E1-a.** Cada hospital permite instalar un contenedor de extracción con acceso de solo lectura a su HCE. *Implicación:* se requiere un acuerdo con el área de TI de cada hospital; si un hospital no lo permite, entrega un archivo CSV diario por un canal seguro (SFTP) y la seudonimización se hace antes del envío con la misma herramienta.
  - **E1-b.** El acceso a SIVIGILA se obtiene mediante convenio con el INS. *Implicación:* mientras no exista el convenio, las enfermedades huérfanas dependen solo de los casos de la red y de los perfiles de Orphanet, y el desempeño en ese grupo será menor.
  - **E1-c.** Un retraso de un día en los datos es aceptable para entrenamiento y monitoreo. *Implicación:* basta con cargas batch diarias; la inferencia en línea no depende de esta etapa.

**Decisiones y justificación.**
- **Batch diario, no *streaming*.** Con ~5.000 consultas diarias (sección 1.2) y reentrenamientos que no necesitan datos al minuto, una carga diaria cubre todas las necesidades. Una arquitectura de *streaming* agregaría infraestructura permanente sin beneficio para este problema.
- **Seudonimización en origen.** Los datos identificables nunca salen del hospital, lo que reduce el riesgo legal (S4) y simplifica los permisos en la nube.
- **Formato Parquet.** Es columnar, comprimido y con tipos de datos, lo que reduce el costo de almacenamiento y de consulta frente a CSV.

**Tecnologías.**

| Tecnología | Uso | Por qué | Alternativas descartadas |
| :--- | :--- | :--- | :--- |
| Contenedor Docker con Python (pandas) | Extracción, seudonimización y conversión a Parquet en cada hospital. | Se instala igual en cualquier hospital, independientemente de su sistema operativo; el equipo ya domina Docker y Python. | Herramientas de integración como Airbyte: más conectores, pero requieren un servidor propio y operación adicional para un volumen bajo. |
| HL7 FHIR | Interfaz de lectura de la HCE cuando el hospital la ofrece. | Es el estándar de interoperabilidad de historias clínicas, en línea con la Ley 2015 de 2020 (interoperabilidad de la historia clínica electrónica en Colombia). | Consultas SQL directas a la base de la HCE: dependen del modelo de datos interno de cada proveedor y se rompen con sus actualizaciones. |
| Amazon S3 (zonas `landing`, `curated` y `quarantine`) | Almacenamiento central de los datos. | Almacenamiento duradero y de bajo costo, con cifrado, versionado de objetos y control de acceso integrados. | Base de datos relacional (Amazon RDS) como almacén principal: costo fijo mayor e innecesario para cargas batch analíticas. Amazon Redshift: sobredimensionado para 1–2 millones de registros. |
| AWS KMS | Cifrado de los datos en reposo. | Gestiona las llaves de cifrado y registra cada uso para auditoría. | Llaves gestionadas manualmente: riesgo operativo y sin auditoría. |
| Apache Spark / Amazon EMR | **No se usa.** | El volumen (1–2 millones de registros) cabe en la memoria de una sola máquina; un clúster distribuido sería sobreingeniería y costo innecesario. | — |
| Apache Kafka / Amazon Kinesis | **No se usa.** | No hay requisito de procesamiento en tiempo real de los datos de entrenamiento (E1-c). | — |

#### E2. Anonimización y gobierno de datos

**Objetivo.** Garantizar que ningún dato identificable del paciente llegue al entorno de entrenamiento, y controlar quién accede a los datos y con qué propósito.

**Entradas → Salidas.** Registros clínicos con identificadores (dentro del hospital) → registros seudonimizados, con cuasi-identificadores generalizados y verificados contra re-identificación.

**Proceso.**
1. **Eliminación de identificadores directos:** nombre, número de documento, dirección, teléfono, correo y número de historia clínica.
2. **Seudonimización:** el identificador del paciente se reemplaza por un código calculado con HMAC-SHA256 y una llave secreta que **solo conserva el hospital**. El mismo paciente recibe siempre el mismo código, lo que permite unir sus consultas y sus confirmaciones posteriores (E11) sin conocer su identidad.
3. **Generalización de cuasi-identificadores:** el municipio se reemplaza por la región y la zona (urbana o rural); las fechas absolutas se reemplazan por intervalos relativos (por ejemplo, días desde el inicio de los síntomas); la edad se conserva en años, porque es una variable clínica relevante.
4. **Verificación de k-anonimato:** antes de enviar cada lote, se comprueba que toda combinación de cuasi-identificadores (edad, sexo, región, diagnóstico) aparezca al menos en **k = 5** pacientes. Los registros que no lo cumplen se generalizan un nivel más (por ejemplo, edad en rangos de 5 años) o se suprimen.
5. **Gobierno en la nube:** permisos por rol, registro de auditoría de cada acceso y política de retención de datos.

**Roles y permisos.**

| Rol | Acceso |
| :--- | :--- |
| Ingeniero de datos | Lectura y escritura en `landing`, `curated` y `quarantine`. |
| Científico de datos | Solo lectura en `curated`. |
| Pipeline automático (E3–E12) | Permisos mínimos por tarea, mediante roles de servicio. |
| Médico validador | Sin acceso a datos crudos; ve métricas y casos agregados en los dashboards (E10). |

**Suposiciones.**
- Globales: S4 (regulación), S6 (acceso a la nube).
- Propias:
  - **E2-a.** Los pacientes autorizaron el uso de sus datos para mejorar la atención, o un comité de ética aprobó su uso secundario seudonimizado. *Implicación:* sin esta base legal el proyecto no puede iniciar; es un requisito previo, no una tarea del pipeline.
  - **E2-b.** En las enfermedades huérfanas, con pocos pacientes por región, el riesgo de re-identificación es alto aun sin identificadores directos. *Implicación:* para estos casos la generalización es más agresiva (región en lugar de zona, edad en rangos), aunque se pierda algo de detalle.
  - **E2-c.** La llave de seudonimización permanece en cada hospital. *Implicación:* el equipo de ML no puede re-identificar pacientes; si un médico necesita relacionar un resultado con su paciente, lo hace dentro del hospital.

**Decisiones y justificación.**
- **Seudonimización con HMAC en lugar de borrar el identificador.** Borrarlo impediría unir la predicción con la confirmación posterior del diagnóstico, que es la base del reentrenamiento (E11, E12).
- **k = 5.** Es un valor habitual en la publicación de datos de salud y equilibra privacidad y utilidad; queda registrado en la configuración por si el comité de ética exige uno mayor.
- **Control de acceso con IAM en lugar de una plataforma de gobierno adicional.** Con un equipo de 3 personas (S3), los roles de IAM y las políticas de S3 cubren las necesidades sin agregar otra herramienta.

**Tecnologías.**

| Tecnología | Uso | Por qué | Alternativas descartadas |
| :--- | :--- | :--- | :--- |
| Python (`hmac`, pandas) | Eliminación de identificadores, seudonimización y generalización. | Los datos son estructurados (S2): las reglas son explícitas y se prueban con pruebas unitarias. | Microsoft Presidio: orientado a detectar datos personales en texto libre, que está fuera del alcance (S2). |
| pycanon | Verificación de k-anonimato de cada lote. | Librería de Python que calcula k-anonimato sobre un DataFrame; se integra al mismo contenedor. | ARX: herramienta completa de anonimización, pero en Java y con interfaz gráfica, difícil de automatizar en el contenedor. |
| AWS IAM y políticas de S3 | Permisos por rol y principio de mínimo privilegio. | Incluido en AWS sin costo adicional y suficiente para el tamaño del equipo. | AWS Lake Formation: permisos a nivel de columna y fila, innecesarios cuando los datos ya llegan seudonimizados. |
| AWS CloudTrail | Registro de auditoría de cada acceso a los datos. | Requisito de trazabilidad (S4); se activa por cuenta sin desarrollo. | — |
| Reglas de ciclo de vida de S3 | Retención y eliminación automática de datos según la política acordada. | Aplica la política sin procesos manuales. | — |

#### E3. Validación y calidad de datos

**Objetivo.** Detectar datos inválidos, incompletos o inconsistentes antes de que lleguen al entrenamiento o al monitoreo, y aislarlos sin detener el resto del pipeline.

**Entradas → Salidas.** Lotes en la zona `landing` → lotes válidos en la zona `curated`; registros rechazados en `quarantine` con el motivo del rechazo; reporte de calidad por lote.

**Proceso.**
1. Cada lote nuevo en `landing` se valida contra un **esquema de datos** que define, para cada variable, su tipo, rango y obligatoriedad.
2. Los registros que no cumplen el esquema se envían a `quarantine` con el motivo del rechazo.
3. Si más del **5 %** de los registros de un lote es rechazado, el lote completo se retiene y se notifica al ingeniero de datos: un porcentaje alto suele indicar un problema en el origen (por ejemplo, un cambio en el sistema del hospital), no errores aislados.
4. Los registros válidos pasan a `curated`, eliminando duplicados por código de paciente y fecha de consulta.
5. Se genera un reporte de calidad del lote (porcentaje de nulos, rechazos por regla, registros por hospital), que alimenta el monitoreo de calidad de datos (E10).

**Ejemplos de reglas del esquema.**

| Variable | Regla |
| :--- | :--- |
| `temperatura` | Número entre 30 y 45 °C. |
| `severidad_dolor` | Entero entre 0 y 10. |
| `duracion_dias` | Entero mayor o igual a 0. |
| `biomarcador_anormal` | 0 o 1. |
| `diagnostico_cie10` | Código con formato CIE-10 válido (letra seguida de dígitos). |
| `edad` | Entero entre 0 y 120. |
| `sintomas_hpo` | Lista de códigos HPO válidos según la versión vigente de la ontología. |

**Suposiciones.**
- Globales: S2 (datos tabulares), S3 (equipo pequeño).
- Propias:
  - **E3-a.** Las reglas de rango se definen con los médicos validadores y cubren los valores fisiológicamente posibles. *Implicación:* valores extremos pero posibles (por ejemplo, 42 °C) no se rechazan; los imposibles (por ejemplo, 60 °C) sí.
  - **E3-b.** El 5 % de rechazo por lote es un umbral inicial. *Implicación:* se ajusta con el historial de los primeros meses y queda en `config/criterios.yaml`.

**Decisiones y justificación.**
- **El mismo esquema valida los datos de entrenamiento y las peticiones al modelo en producción (E9).** Así, el modelo nunca recibe en producción un dato que habría sido rechazado en entrenamiento. El prototipo ya aplica este principio a menor escala: valida los campos obligatorios y convierte los tipos antes de predecir.
- **Cuarentena en lugar de descartar.** Los registros rechazados se conservan para analizar la causa (RCA en E10) y, si el error es corregible, reprocesarlos.

**Tecnologías.**

| Tecnología | Uso | Por qué | Alternativas descartadas |
| :--- | :--- | :--- | :--- |
| Pandera | Definición del esquema y validación de cada lote y de cada petición. | Los esquemas se escriben en Python, junto al código, y se prueban con pytest; es liviana y no requiere servidor. | Great Expectations: más completa (reportes HTML, perfiles automáticos), pero con una configuración y curva de aprendizaje que no se justifican para un esquema de ~20 variables y un equipo de 3 personas. |
| Amazon S3 (`curated`, `quarantine`) | Separación de datos válidos y rechazados. | Reutiliza el almacenamiento de E1, sin componentes adicionales. | — |

#### E4. Ingeniería de características y versionamiento

**Objetivo.** Transformar los datos validados en las variables que usa el modelo, calcularlas exactamente igual en entrenamiento y en producción, y versionar cada conjunto de datos de entrenamiento.

**Entradas → Salidas.** Datos en `curated` → conjunto de entrenamiento versionado (archivo Parquet con un identificador de versión) y un paquete de Python con las transformaciones.

**Variables del modelo.**

| Grupo | Variables |
| :--- | :--- |
| Signos vitales | Temperatura, frecuencia cardíaca, presión arterial, saturación de oxígeno. |
| Evolución | Duración de los síntomas en días, severidad del dolor (0–10). |
| Laboratorio | Biomarcadores normalizados y bandera de resultado anormal. |
| Demografía | Edad, sexo, zona (urbana / rural). |
| Síntomas | Presencia o ausencia de cada síntoma, codificado con términos HPO. |

**Proceso.**
1. Las transformaciones (unidades, normalización, codificación de síntomas a HPO, tratamiento de nulos) se implementan en un **paquete de Python de características**, con pruebas unitarias.
2. Un proceso de construcción aplica el paquete sobre `curated` y produce el conjunto de entrenamiento.
3. El conjunto se registra con **DVC**, que guarda el archivo en S3 y deja en Git un pequeño archivo con su huella (hash).
4. El hash del conjunto queda asociado a cada entrenamiento en el registro de experimentos (E5) y a cada modelo en el registro de modelos (E7).
5. El servicio de inferencia (E9) instala la **misma versión** del paquete para transformar las peticiones del médico.

**Suposiciones.**
- Globales: S2 (datos tabulares), S3 (equipo pequeño).
- Propias:
  - **E4-a.** En el momento de la consulta, todas las variables las aporta el médico o el sistema del consultorio; el modelo no necesita consultar datos históricos del paciente para predecir. *Implicación:* no se requiere un almacén de características en línea.
  - **E4-b.** Los síntomas pueden codificarse con la ontología HPO. *Implicación:* los síntomas del paciente se pueden comparar directamente con los perfiles de enfermedades raras de Orphanet, que usan la misma ontología (base de la búsqueda por similitud en E5).

**Decisiones y justificación.**
- **Paquete de características compartido en lugar de un Feature Store.** Un Feature Store resuelve el acceso a características históricas en línea y el trabajo de varios equipos sobre las mismas variables; ninguna de las dos situaciones aplica aquí (E4-a, S3). Un paquete versionado, usado por entrenamiento e inferencia, evita igualmente el *training-serving skew*, sin operar un servicio adicional.
- **Codificación de síntomas con HPO.** Une en un mismo lenguaje los datos de la red y los perfiles de Orphanet, lo que permite trabajar con enfermedades huérfanas que tienen muy pocos casos propios.
- **DVC para versionar datos.** Responde a la pregunta regulatoria "¿con qué datos exactos se entrenó el modelo que atendió a este paciente?" (S4).

**Tecnologías.**

| Tecnología | Uso | Por qué | Alternativas descartadas |
| :--- | :--- | :--- | :--- |
| Python (pandas, scikit-learn `Pipeline`) | Transformaciones de características. | Las mismas transformaciones se serializan con el modelo y se aplican en inferencia; es el estándar para datos tabulares. | — |
| DVC con almacenamiento en S3 | Versionamiento de los conjuntos de entrenamiento. | Versiona datos con la misma lógica que Git versiona código, sin servidor propio; reutiliza el bucket de S3. | Versionado de objetos de S3 por sí solo: guarda versiones, pero no las vincula con el commit de código que las produjo. |
| Ontología HPO | Codificación estándar de síntomas. | Lenguaje común con Orphanet para enfermedades raras. | Texto libre o códigos propios de cada hospital: impiden comparar entre hospitales y con Orphanet. |
| Feature Store (Feast, Amazon SageMaker Feature Store) | **No se usa.** | No hay características históricas que consultar en línea (E4-a) ni varios equipos compartiendo variables (S3). | — |

### Fase de Desarrollo

#### E5. Entrenamiento y experimentación

**Objetivo.** Entrenar un modelo que clasifique el estado clínico del paciente con buen desempeño en las enfermedades comunes, y que además alerte sobre posibles enfermedades huérfanas a pesar de los pocos casos disponibles.

**Entradas → Salidas.** Conjunto de entrenamiento versionado (E4) → **paquete de modelo candidato** (*challenger*) con tres componentes, más los experimentos registrados con sus parámetros, métricas y versión de datos.

**Arquitectura del modelo.** Ningún algoritmo único resuelve bien los dos extremos del problema, por lo que el paquete combina tres componentes:

| Componente | Qué resuelve | Técnica | Por qué esta técnica |
| :--- | :--- | :--- | :--- |
| **1. Clasificador de estado clínico** | Asigna uno de los 5 estados y una probabilidad para cada uno. | LightGBM con pesos por clase y calibración de probabilidades (isotónica). | Es de los algoritmos con mejor desempeño en datos tabulares, maneja valores faltantes, entrena en minutos en CPU, el modelo pesa pocos megabytes y es compatible con SHAP. |
| **2. Buscador de enfermedades huérfanas por similitud** | Compara los síntomas HPO del paciente con los perfiles de ~6.000 enfermedades raras de Orphanet y devuelve las más parecidas. | Similitud del coseno entre el vector de síntomas del paciente y el perfil de cada enfermedad, ponderando cada síntoma por la frecuencia con que Orphanet lo reporta en esa enfermedad. | No necesita casos de entrenamiento: funciona aunque una enfermedad tenga cero pacientes en la red. Los casos confirmados (E11) se usan para ajustar el umbral de la alerta, no para aprender la enfermedad desde cero. |
| **3. Detector de casos atípicos** | Identifica pacientes cuyo cuadro no se parece a los casos conocidos de enfermedades comunes. | Isolation Forest sobre las mismas variables del clasificador. | Liviano, sin etiquetas y efectivo en datos tabulares; un caso atípico con baja confianza del clasificador es una señal de posible enfermedad rara. |

**Regla de la alerta de enfermedad huérfana.** Se activa si (a) la similitud con alguna enfermedad rara supera el umbral τ, o (b) el paciente es atípico **y** la probabilidad máxima del clasificador es baja. Los umbrales se eligen en el conjunto de validación para cumplir el Recall y la precisión fijados en E0. La alerta incluye las 3 enfermedades raras más parecidas, como sugerencia para que el médico considere estudios adicionales.

**Proceso.**
1. **Partición de datos sin fuga:**
   - Prueba temporal: los últimos 3 meses de datos se reservan como conjunto de prueba, para simular el desempeño con pacientes futuros.
   - Por paciente: todas las consultas de un mismo paciente quedan en el mismo conjunto (validación cruzada estratificada por grupos), para que el modelo no "reconozca" pacientes en lugar de aprender patrones.
2. **Tratamiento del desbalance:** pesos por clase inversamente proporcionales a la frecuencia de cada estado.
3. **Búsqueda de hiperparámetros:** búsqueda bayesiana con un presupuesto fijo (por ejemplo, 50 intentos), optimizando el F1 macro con la restricción de Recall de E0.
4. **Calibración** de las probabilidades del clasificador sobre el conjunto de validación.
5. **Ajuste de los umbrales de la alerta** de enfermedad huérfana (componentes 2 y 3).
6. **Empaquetado:** los tres componentes, junto con el paquete de características (E4), se guardan como un único artefacto de modelo.
7. **Registro de cada experimento:** parámetros, métricas, hash de los datos (DVC), commit del código y artefactos.

**Suposiciones.**
- Globales: S2 (datos tabulares), S3 (equipo pequeño), S5 (etiquetas tardías), S7 (modo local liviano).
- Propias:
  - **E5-a.** Los perfiles de Orphanet describen bien la presentación de cada enfermedad rara en la población de la red. *Implicación:* si una enfermedad se presenta distinto en Colombia, la similitud fallará; los casos confirmados (E11) permiten detectar esas diferencias y ajustar los umbrales.
  - **E5-b.** Los 3 meses más recientes son representativos de los pacientes futuros. *Implicación:* si ocurre un cambio brusco (por ejemplo, una epidemia), el conjunto de prueba deja de serlo; el monitoreo (E10) lo detecta como *drift*.
  - **E5-c.** Con decenas de casos por enfermedad huérfana, las métricas de ese grupo tienen alta varianza. *Implicación:* se reportan con intervalos de confianza (*bootstrap*), y las decisiones del *quality gate* consideran el límite inferior del intervalo, no solo el valor puntual.

**Decisiones y justificación.**
- **Similitud con perfiles en lugar de aprendizaje *few-shot* con redes neuronales** (propuesto en la versión 1). Las redes prototípicas requieren GPU, más casos de los disponibles y un equipo con experiencia en *deep learning*; la similitud sobre HPO resuelve el mismo problema con conocimiento médico ya curado, corre en cualquier computador y es fácil de explicar al médico ("estos síntomas coinciden con los de la enfermedad X").
- **Pesos por clase en lugar de SMOTE** (propuesto en la versión 1). Generar pacientes sintéticos puede producir combinaciones de síntomas clínicamente imposibles, y si se aplica antes de la partición, filtra información al conjunto de prueba.
- **Un único paquete de modelo para nube y modo local.** Todos los componentes corren en CPU y ocupan pocos megabytes (S7), lo que evita mantener dos modelos distintos.
- **Entrenamiento con trabajos bajo demanda.** El entrenamiento se ejecuta pocas veces al mes (E12); pagar solo por esos minutos es más barato que mantener una máquina encendida.

**Tecnologías.**

| Tecnología | Uso | Por qué | Alternativas descartadas |
| :--- | :--- | :--- | :--- |
| LightGBM | Clasificador de estado clínico. | Alto desempeño en datos tabulares, rápido en CPU y modelo liviano. | XGBoost: desempeño similar, pero entrenamiento más lento en CPU para este tamaño de datos. Redes neuronales: no superan a los árboles en datos tabulares de este tamaño y son menos explicables. |
| scikit-learn | Isolation Forest, calibración, partición estratificada por grupos y métricas. | Estándar de la industria, ya usado en el paquete de características (E4). | — |
| NumPy / SciPy (matrices dispersas) | Búsqueda por similitud sobre los perfiles HPO. | ~6.000 enfermedades por unos miles de síntomas caben en memoria como matriz dispersa; la búsqueda toma milisegundos. | Base de datos vectorial (por ejemplo, OpenSearch o Pinecone): pensada para millones de vectores; aquí sería un servicio adicional sin beneficio. |
| Optuna | Búsqueda de hiperparámetros. | Búsqueda bayesiana con pocas líneas de código y sin servidor; registra cada intento en MLflow. | Búsqueda en malla: muchos más entrenamientos para el mismo resultado. SageMaker Automatic Model Tuning: agrega costo y configuración para un problema que cabe en un solo trabajo. |
| Amazon SageMaker Training Jobs (instancias CPU, con capacidad *spot*) | Ejecución del entrenamiento. | Se paga solo por la duración del trabajo y la capacidad *spot* reduce aún más el costo; el código de entrenamiento corre en una imagen Docker construida por CI/CD (E8). | Instancia EC2 permanente: costo fijo aunque no se entrene. GPU: innecesaria para los componentes elegidos. |
| Amazon SageMaker Studio (JupyterLab) | Exploración y experimentación de los científicos de datos. | Acceso controlado por IAM a los datos de `curated` sin descargarlos a computadores personales (S4); las instancias se apagan automáticamente por inactividad. | Notebooks en los computadores del equipo: los datos de salud saldrían del entorno controlado. |
| MLflow (seguimiento de experimentos) | Registro de parámetros, métricas, versión de datos y artefactos de cada entrenamiento. | Ver E7. | — |

#### E6. Evaluación y *quality gate*

**Objetivo.** Decidir con criterios objetivos y verificables si un modelo candidato puede reemplazar al modelo en producción.

**Entradas → Salidas.** Modelo candidato (*challenger*) y modelo en producción (*champion*) → decisión **aprobado / rechazado**, con un reporte de evaluación que queda guardado junto al modelo.

**Proceso.**
1. **Métricas técnicas** sobre el conjunto de prueba temporal (E5): Recall y precisión por estado, F1 macro, PR-AUC, matriz de confusión y error de calibración (ECE). Para la alerta de enfermedad huérfana: Recall y precisión, con intervalos de confianza (E5-c).
2. **Comparación contra los umbrales** de `config/criterios.yaml` (E0). Si cualquier criterio no se cumple, el candidato se rechaza.
3. **Sesgo y equidad:** las mismas métricas se calculan por subgrupo (sexo, grupo de edad, zona urbana / rural y hospital). Si la diferencia de Recall entre subgrupos supera el umbral de E0, el candidato se rechaza.
4. **Comparación *champion* vs. *challenger*** sobre el mismo conjunto de prueba. El candidato se aprueba solo si cumple todos los criterios **y** no empeora el Recall de ningún estado crítico (`AGUDA`, `CRÓNICA`, `TERMINAL`) en más de 1 punto porcentual frente al modelo en producción.
5. **Explicabilidad:** se generan la importancia global de las variables y explicaciones individuales (SHAP) para una muestra de casos, incluidos todos los errores en estados críticos.
6. **Validación clínica:** un médico validador revisa el reporte y la muestra de explicaciones, y confirma que las decisiones del modelo son coherentes con la semiología médica (por ejemplo, que la fiebre alta pese en `ENFERMEDAD AGUDA` y no en `NO ENFERMO`). Su aprobación queda registrada en el registro de modelos (E7) con su nombre y la fecha.
7. Si el candidato se rechaza, el reporte indica qué criterio falló y el equipo vuelve a E5.

**Suposiciones.**
- Globales: S1 (apoyo al diagnóstico), S4 (regulación), S5 (etiquetas tardías).
- Propias:
  - **E6-a.** Existe al menos un médico validador disponible para revisar cada candidato en un plazo de una semana. *Implicación:* el reentrenamiento (E12) no puede ser 100 % automático; un modelo nuevo tarda días, no minutos, en llegar a producción. Para este problema es aceptable: la seguridad del paciente pesa más que la velocidad.
  - **E6-b.** Los subgrupos de equidad tienen suficientes casos para medir. *Implicación:* los subgrupos con menos de 30 casos confirmados se reportan, pero no bloquean la aprobación, y se marcan para revisión manual.

**Decisiones y justificación.**
- **La aprobación humana es el último paso, no el primero.** Los criterios automáticos descartan rápido los candidatos claramente malos, y el médico solo revisa los que ya pasaron, lo que hace viable su participación con un equipo pequeño.
- **No empeorar los estados críticos frente al modelo actual.** Un modelo con mejor F1 macro, pero que omite más casos agudos, sería un retroceso clínico.
- **Equidad como criterio bloqueante.** Es uno de los problemas de los modelos en producción (sesgo y equidad) y, en salud, un modelo que funciona peor en zonas rurales profundiza una desigualdad existente.

**Tecnologías.**

| Tecnología | Uso | Por qué | Alternativas descartadas |
| :--- | :--- | :--- | :--- |
| scikit-learn (métricas) | Recall, precisión, F1, PR-AUC, matriz de confusión y calibración. | Ya forma parte del stack (E4, E5). | — |
| Fairlearn | Métricas por subgrupo y diferencias entre subgrupos. | Calcula cualquier métrica de scikit-learn por subgrupo en pocas líneas. | Cálculo manual por subgrupo: más código propio que mantener y probar. |
| SHAP | Explicaciones globales e individuales. | Estándar para modelos de árboles (TreeExplainer, rápido y exacto); la misma explicación se muestra al médico en producción (E9). | LIME: explicaciones aproximadas e inestables entre ejecuciones, menos adecuadas para auditoría. |
| MLflow | Reporte de evaluación como artefacto del modelo y registro de la aprobación del médico. | Ver E7. | — |

#### E7. Registro de modelos

**Objetivo.** Guardar cada modelo con toda la información necesaria para reproducirlo, auditarlo, desplegarlo y revertirlo.

**Entradas → Salidas.** Modelo aprobado en E6 → versión registrada con el alias `champion`, lista para que la tome el despliegue (E9).

**Proceso.**
1. Cada candidato que llega a E6 se registra como una nueva versión, con el alias `challenger`.
2. Cada versión guarda:
   - el artefacto del modelo (los tres componentes de E5 y el paquete de características);
   - el hash del conjunto de datos (DVC);
   - el commit del código de entrenamiento;
   - la imagen Docker usada para entrenar;
   - las métricas y el reporte de evaluación (E6);
   - la aprobación del médico validador.
3. Al aprobarse, el alias `champion` pasa a la nueva versión. La versión anterior se conserva con el alias `anterior`.
4. **Reversión (*rollback*):** si el nuevo modelo presenta problemas en producción, basta con devolver el alias `champion` a la versión `anterior`; el despliegue (E9) toma el cambio sin reconstruir nada.

**Suposiciones.**
- Globales: S3 (equipo pequeño), S4 (regulación), S6 (acceso a la nube).
- Propias:
  - **E7-a.** Todas las versiones de modelos que estuvieron en producción se conservan indefinidamente. *Implicación:* el costo de almacenamiento crece, pero es bajo (pocos megabytes por versión) y es necesario para auditar cualquier predicción pasada (S4).

**Decisiones y justificación.**
- **Alias en lugar de copiar archivos entre entornos.** El despliegue siempre pide "el `champion`", así que promover o revertir un modelo es un cambio de una línea de metadatos, sin riesgo de copiar el archivo equivocado.
- **MLflow gestionado en lugar de un servidor propio.** Un servidor MLflow autogestionado exige que el equipo de 3 personas administre la máquina, la base de datos, las copias de seguridad y las actualizaciones; la versión gestionada elimina esa carga.

**Tecnologías.**

| Tecnología | Uso | Por qué | Alternativas descartadas |
| :--- | :--- | :--- | :--- |
| MLflow gestionado en Amazon SageMaker (seguimiento de experimentos y registro de modelos) | Experimentos (E5), reportes de evaluación (E6) y versiones de modelos con alias. | MLflow es el estándar abierto de seguimiento y registro de modelos; la versión gestionada de AWS se integra con IAM y S3 sin servidor que mantener. Si en el futuro se cambia de proveedor, los experimentos y modelos siguen en un formato abierto. | MLflow en una instancia EC2 propia: carga de mantenimiento para el equipo. Amazon SageMaker Model Registry: nativo de AWS, pero separado de la interfaz de experimentos de MLflow, lo que obligaría a usar dos herramientas. Weights & Biases: servicio externo de pago, con los metadatos de salud fuera de la cuenta de AWS. |

### Fase de Despliegue

#### E8. CI/CD

**Objetivo.** Garantizar que todo cambio de código o de infraestructura se pruebe automáticamente antes de integrarse, y que llegue a producción de forma repetible, revisada y reversible.

**Entradas → Salidas.** Cambios en el repositorio (*pull requests*) → imágenes Docker probadas y publicadas en Amazon ECR, infraestructura actualizada y servicio desplegado en *staging* y luego en producción.

**Organización del repositorio.** Un único repositorio contiene todo lo que se despliega:

| Carpeta | Contenido |
| :--- | :--- |
| `features/` | Paquete de características compartido (E4). |
| `entrenamiento/` | Código de entrenamiento y evaluación (E5, E6). |
| `servicio/` | API de inferencia e interfaz web para el médico (E9). |
| `jobs/` | Procesos batch: validación de datos (E3) y monitoreo (E10). |
| `pipelines/` | Definición de los flujos orquestados (T1). |
| `infra/` | Infraestructura como código (Terraform). |
| `config/` | Criterios y umbrales (`criterios.yaml`, E0). |

**CI, CD y CT: tres ciclos distintos.**
- **CI (integración continua):** prueba cada cambio de código antes de integrarlo.
- **CD (despliegue continuo):** lleva el código ya integrado a *staging* y a producción.
- **CT (entrenamiento continuo):** produce y promueve **modelos** nuevos (E12). El modelo **no** viaja dentro de la imagen: el servicio carga la versión con el alias `champion` desde el registro (E7). Así, un modelo nuevo se despliega sin reconstruir la imagen, y un cambio de código no obliga a reentrenar.

**Proceso.**

*Flujo 1 — En cada pull request (CI):*
1. Análisis estático del código con *ruff*.
2. Pruebas unitarias con pytest: transformaciones de características, esquemas de validación, componentes del modelo y endpoints de la API.
3. Prueba de integración: se entrena un modelo pequeño con datos sintéticos y se consulta a través del contenedor del servicio, verificando que se puedan obtener los 5 estados y la alerta de enfermedad huérfana.
4. Construcción de las imágenes Docker y `terraform plan`, cuyo resultado se publica como comentario en el *pull request*.
5. El *pull request* solo se puede integrar si todo lo anterior pasa y lo aprueba otro integrante del equipo. Los cambios en `config/criterios.yaml` requieren además la aprobación de un médico validador.

*Flujo 2 — En cada integración a `main` (CD):*
1. Se construyen las imágenes, etiquetadas con el *hash* corto del commit, y se publican en Amazon ECR, que las analiza en busca de vulnerabilidades conocidas.
2. Se aplica la infraestructura (`terraform apply`) y se despliega el servicio en **staging**.
3. **Pruebas de humo** en *staging*: verificación de estado del servicio y predicción de un conjunto fijo de casos con resultado conocido, uno por estado.
4. **Aprobación manual** de un integrante del equipo para pasar a producción.
5. Despliegue en **producción** de forma gradual: las tareas nuevas reemplazan a las anteriores solo si pasan las verificaciones de salud; si fallan, el despliegue se revierte automáticamente.

El prototipo implementado ya aplica una versión reducida de ambos flujos: pruebas con pytest y comentarios en cada *pull request*, y publicación de la imagen en cada integración a `main` (ver [`docs/servicio-docker.md`](docs/servicio-docker.md)).

**Suposiciones.**
- Globales: S3 (equipo pequeño), S4 (regulación), S6 (acceso a la nube).
- Propias:
  - **E8-a.** El repositorio está en GitHub, con un plan que permite ambientes con aprobadores obligatorios (incluido en repositorios públicos o en planes de pago para repositorios privados). *Implicación:* si no se cuenta con ese plan, la aprobación manual de producción se reemplaza por un *pull request* aprobado sobre una rama de producción.
  - **E8-b.** *Staging* replica la configuración de producción a menor escala y **solo usa datos sintéticos**. *Implicación:* duplica parte del costo de infraestructura, pero evita exponer datos de salud en un ambiente de pruebas.

**Decisiones y justificación.**
- **Separar el despliegue del código y el del modelo.** Son ciclos con ritmos y responsables distintos: el código cambia cuando el equipo lo decide; el modelo, cuando el monitoreo o los nuevos datos lo justifican y el médico lo aprueba.
- **Aprobación manual antes de producción.** En un sistema clínico, un error en producción afecta a pacientes; un minuto de revisión humana es un costo menor.
- **Infraestructura como código.** Toda la infraestructura de AWS queda descrita en archivos revisables por *pull request*, lo que permite reconstruirla, auditar cambios y crear *staging* idéntico a producción.

**Tecnologías.**

| Tecnología | Uso | Por qué | Alternativas descartadas |
| :--- | :--- | :--- | :--- |
| GitHub y GitHub Actions | Repositorio, revisiones y ejecución de los flujos de CI/CD. | El equipo ya lo usa en el prototipo; integrado con los *pull requests* y sin servidores propios. | Jenkins: requiere operar un servidor. AWS CodePipeline: obligaría a mover el flujo de revisión fuera de GitHub. |
| ruff y pytest | Análisis estático y pruebas automatizadas. | Rápidos y estándar en Python; pytest ya se usa en el prototipo. | — |
| Docker | Empaquetado de servicio, entrenamiento y procesos batch. | El mismo artefacto corre en CI, en AWS y en el computador del médico (E9). | — |
| Amazon ECR | Registro privado de imágenes para producción. | Privado, en la misma región que el resto de la infraestructura, con permisos de IAM y análisis de vulnerabilidades. El prototipo usa GitHub Packages, suficiente para una imagen pública de demostración. | GitHub Packages en producción: permisos fuera de IAM y descargas desde fuera de AWS en cada despliegue. |
| Terraform (estado en S3 con bloqueo) | Infraestructura como código. | Declarativo, ampliamente usado y con `plan` revisable antes de aplicar cambios; no ata la definición de infraestructura a un solo proveedor. | AWS CloudFormation: más verboso y exclusivo de AWS. AWS CDK: requiere programar la infraestructura, más complejo de revisar. Configuración manual en la consola: no es reproducible ni auditable. |
| OIDC entre GitHub Actions y AWS | Autenticación de los flujos en AWS. | Credenciales temporales por ejecución, sin llaves de acceso guardadas en GitHub. | Llaves de acceso de larga duración: riesgo de filtración. |
| GitHub Environments | Aprobación manual antes de producción. | Integrado en GitHub Actions, con registro de quién aprobó cada despliegue. | — |

#### E9. Despliegue y *serving*

> Pendiente.

### Fase de Monitoreo y Mejora Continua

#### E10. Monitoreo

> Pendiente.

#### E11. Retroalimentación del médico

> Pendiente.

#### E12. *Continuous Training*

> Pendiente.

### Procesos Transversales

#### T1. Orquestación

**Objetivo.** Ejecutar sin intervención manual los procesos recurrentes del pipeline: dispararlos en el momento correcto, encadenar sus pasos, reintentar los que fallen y avisar al equipo cuando algo no se pueda recuperar.

**Entradas → Salidas.** Horarios y eventos (llegada de un lote, alerta de *drift*, nuevos casos confirmados) → ejecuciones de los flujos, con historial de cada paso y notificaciones de falla.

**Modos de procesamiento.** El pipeline combina dos modos, y ninguno requiere *streaming*:
- **Batch:** ingesta, validación, monitoreo y entrenamiento. Se ejecutan por horario o por evento, y los coordina esta etapa.
- **En línea (petición-respuesta):** la inferencia durante la consulta (E9). No pasa por el orquestador.

**Flujos orquestados.**

| Flujo | Disparador | Pasos | Etapas |
| :--- | :--- | :--- | :--- |
| **F1. Validación de lotes** | Llegada de un archivo a la zona `landing` de S3. | Validar el lote → mover registros a `curated` o `quarantine` → generar reporte de calidad → notificar si se retiene el lote. | E3 |
| **F2. Monitoreo diario** | Horario: todos los días a las 6:00. | Calcular *drift* y calidad sobre los datos y predicciones del día anterior → publicar métricas → disparar alertas si se superan umbrales. | E10 |
| **F3. Reentrenamiento** | Horario mensual, alerta de *drift* de F2 o acumulación de nuevos casos confirmados (E11). | Construir y versionar el conjunto de datos → entrenar → evaluar → registrar como `challenger` → **esperar la aprobación del médico** → promover a `champion`. | E4–E7, E12 |
| **F4. Fuentes externas** | Horario: trimestral (SIVIGILA) y semestral (Orphadata). | Descargar → seudonimizar o actualizar perfiles → validar. | E1, E3 |

**Proceso.**
1. **EventBridge** dispara cada flujo: con reglas sobre eventos (por ejemplo, la creación de un objeto en S3 o una alerta de monitoreo) o con horarios (EventBridge Scheduler).
2. **Step Functions** ejecuta cada flujo como una máquina de estados: llama a cada paso, espera su resultado y decide el siguiente.
3. Cada paso corre en el servicio adecuado:
   - procesos batch (validación, características, monitoreo): tareas de **ECS Fargate** con las imágenes de `jobs/`;
   - entrenamiento: **SageMaker Training Jobs** (E5).
4. **Reintentos:** cada paso se reintenta hasta 3 veces con espera creciente ante fallas transitorias.
5. **Notificaciones:** si un paso falla definitivamente, se envía un aviso al equipo por correo y por el canal de chat del equipo.
6. **Aprobación humana dentro del flujo:** en F3, Step Functions pausa la ejecución y envía al médico validador el enlace al reporte de evaluación (E6). La ejecución continúa solo cuando el médico aprueba o rechaza, sin que ningún servidor quede esperando.
7. Las máquinas de estados se definen como código en `pipelines/` y se despliegan con CI/CD (E8), igual que el resto de la infraestructura.

**Suposiciones.**
- Globales: S3 (equipo pequeño), S6 (acceso a la nube).
- Propias:
  - **T1-a.** El número de flujos es bajo (4) y cambia poco. *Implicación:* no se necesita un orquestador con interfaz para que muchos equipos creen y administren cientos de flujos.
  - **T1-b.** Los procesos batch caben en la memoria de una sola tarea (hasta 120 GB en Fargate). *Implicación:* no se requiere procesamiento distribuido; si el volumen creciera varios órdenes de magnitud, se reevaluaría (ver alternativas).

**Decisiones y justificación.**
- **Un orquestador dedicado en lugar de *cron* en GitHub Actions.** GitHub Actions es el lugar correcto para CI/CD (E8), pero no para operar el sistema: sus horarios pueden retrasarse, se desactivan automáticamente después de 60 días sin actividad en repositorios públicos, y esperar trabajos largos consume minutos de ejecución. Separar CI/CD de la operación también simplifica el análisis de fallas.
- **Step Functions además de EventBridge.** EventBridge por sí solo puede disparar cada paso cuando termina el anterior, pero el flujo quedaría repartido en reglas sueltas, sin reintentos ni manejo de errores centralizados, y sería difícil ver dónde falló una ejecución. Step Functions muestra cada ejecución como un diagrama con el estado de cada paso.
- **Servicios sin servidor (*serverless*).** No hay máquinas que mantener ni costo fijo: con 4 flujos y unas pocas ejecuciones diarias, el costo de orquestación es de pocos dólares al mes.
- **ECS Fargate para los procesos batch, no AWS Lambda.** Lambda limita cada ejecución a 15 minutos y 10 GB de memoria, un riesgo para procesar 1–2 millones de registros con pandas; Fargate no tiene límite de duración y usa las mismas imágenes Docker del resto del pipeline.

**Tecnologías.**

| Tecnología | Uso | Por qué |
| :--- | :--- | :--- |
| Amazon EventBridge (reglas y Scheduler) | Disparo de los flujos por evento o por horario. | Sin servidor, integrado con S3, CloudWatch y Step Functions. |
| AWS Step Functions | Coordinación de los pasos, reintentos, manejo de errores, espera de la aprobación del médico e historial de ejecuciones. | Sin servidor, con integración directa con ECS y SageMaker, y visualización de cada ejecución. |
| Amazon ECS Fargate | Ejecución de los procesos batch en contenedores. | Sin límite de duración, sin servidores que administrar, y reutiliza las imágenes de CI/CD. |
| Amazon SNS | Notificaciones de falla y de aprobación pendiente. | Envía el mismo aviso a correo y a canales de chat. |

**Alternativas evaluadas.**

| Alternativa | Por qué se descartó |
| :--- | :--- |
| GitHub Actions programado | Horarios no garantizados, desactivación automática por inactividad y mezcla de CI/CD con operación (ver decisiones). |
| Solo EventBridge | Flujo disperso, sin reintentos ni visibilidad centralizada. |
| Amazon SageMaker Pipelines | Cubre solo los pasos de ML (F3); la ingesta y el monitoreo necesitarían otro orquestador, y el equipo tendría que operar dos. |
| Prefect o Dagster | Buena experiencia de desarrollo, pero requieren operar su servidor o pagar su servicio, sin beneficio adicional para 4 flujos. |
| **Apache Airflow** (Amazon MWAA o autogestionado) | Es el estándar de la industria y el que propone el ejemplo de referencia del curso. Sin embargo, MWAA tiene un costo fijo de cientos de dólares al mes aunque no se ejecute ningún flujo, y la versión autogestionada exige mantener servidor web, planificador, base de datos y *workers*. Para 4 flujos y un equipo de 3 personas, es sobredimensionado. **Sería la opción adecuada** si el número de flujos creciera a decenas, si varios equipos compartieran el orquestador, o si parte del pipeline debiera correr en la infraestructura propia de los hospitales o en más de una nube, porque Airflow no depende de un proveedor. |
| **Apache Spark** | Ver E1: el volumen de datos cabe en una sola máquina. Se reevaluaría junto con Airflow si los datos crecieran varios órdenes de magnitud. |

#### T2. Seguridad y cumplimiento normativo

> Pendiente.

## 5. Tecnologías Seleccionadas y Justificación

> Pendiente.

## 6. Prototipo Implementado

> Pendiente.
