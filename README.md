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

> Pendiente.

## 5. Tecnologías Seleccionadas y Justificación

> Pendiente.

## 6. Prototipo Implementado

> Pendiente.
