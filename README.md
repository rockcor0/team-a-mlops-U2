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

> Pendiente.

### Fase de Datos

#### E1. Ingesta de datos

> Pendiente.

#### E2. Anonimización y gobierno de datos

> Pendiente.

#### E3. Validación y calidad de datos

> Pendiente.

#### E4. Ingeniería de características y versionamiento

> Pendiente.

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
