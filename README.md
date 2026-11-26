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
| **S7** | El **modo local** se ejecuta en el computador de un consultorio: ~4 GB de RAM, sin GPU y con conectividad intermitente. | El modelo que se despliega localmente debe ser liviano y funcionar sin conexión. Los componentes pesados (por ejemplo, la búsqueda por similitud sobre perfiles de enfermedades huérfanas a gran escala) solo están disponibles en el modo nube. |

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

> Pendiente.

#### E6. Evaluación y *quality gate*

> Pendiente.

#### E7. Registro de modelos

> Pendiente.

### Fase de Despliegue

#### E8. CI/CD

> Pendiente.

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

> Pendiente.

#### T2. Seguridad y cumplimiento normativo

> Pendiente.

## 5. Tecnologías Seleccionadas y Justificación

> Pendiente.

## 6. Prototipo Implementado

> Pendiente.
