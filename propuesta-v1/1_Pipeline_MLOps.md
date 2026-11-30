# Punto 1: Propuesta de Pipeline de MLOps End-to-End para Predicción de Enfermedades Comunes y Huérfanas

**Asignatura:** Electiva III — MLOps Engineering (Maestría en Inteligencia Artificial Aplicada)  
**Caso de Estudio:** Sistema de Soporte a la Decisión Clínica (CDSS) basado en Machine Learning para la detección temprana y clasificación de enfermedades comunes (alta disponibilidad de datos) y enfermedades huérfanas o raras (baja disponibilidad de datos) a partir de síntomas y variables clínicas del paciente.

---

## 1. Panorama General de la Solución

El principal desafío de ingeniería y ciencia de datos en este problema médico es la **asimetría extrema en el volumen de información** (*distribución de cola larga* o *Long-Tail Distribution*):

- **Enfermedades comunes:** Cuentan con miles o millones de registros históricos que permiten entrenar modelos supervisados tradicionales con alta capacidad de generalización.
- **Enfermedades huérfanas (raras):** Cuentan con muy pocos casos documentados, lo que provoca que un modelo convencional tienda a ignorarlas si se optimiza únicamente la exactitud global (*Accuracy*).

Para resolver este problema de forma viable y sostenible en el tiempo, se propone un **Pipeline de MLOps End-to-End con retroalimentación clínica (*Human-in-the-Loop* y *Continuous Training*)**, estructurado en tres grandes fases: **1. Diseño**, **2. Desarrollo** y **3. Producción y Monitoreo**.

---

## 2. Diagrama General del Pipeline de MLOps

```mermaid
flowchart TB
    subgraph F1["FASE 1: DISEÑO Y GESTIÓN DE DATOS"]
        D1["Fuentes de Datos Clínicos\n- Historias Clínicas Electrónicas (HCE)\n- Resultados de Laboratorio / Biomarcadores\n- Registros de Enfermedades Huérfanas (Orphanet / INS)"]
        D2["Ingesta, Anonimización y Gobernanza\n- Protección de privacidad (HIPAA / Habeas Data)\n- Limpieza, estandarización CIE-10 y manejo de nulos"]
        D3["Almacenamiento y Versionamiento de Datos\n- Feature Store Clínica\n- Control de versiones de datasets (ej. DVC)"]
        D1 --> D2 --> D3
    end

    subgraph F2["FASE 2: DESARROLLO, ENTRENAMIENTO Y VALIDACIÓN"]
        M1["Preprocesamiento y Balanceo\n- Estratificación de clases\n- Cost-Sensitive Learning / SMOTE controlado\n- Extracción de síntomas desde texto clínico (NLP)"]
        M2["Arquitectura de Modelado Híbrido\n1. Clasificador Supervisado (XGBoost / LightGBM) -> Enf. Comunes\n2. Detector de Atípicos / Few-Shot Learning -> Enf. Huérfanas"]
        M3["Validación Clínica y Técnica\n- Métricas por subgrupo: Recall (Sensibilidad), F1-Macro, PR-AUC\n- Explicabilidad (SHAP / LIME) para interpretación médica"]
        M4["Registro de Experimentos y Modelos\n- Experiment Tracking y Model Registry (ej. MLflow)"]
        D3 --> M1 --> M2 --> M3 --> M4
    end

    subgraph F3["FASE 3: PRODUCCIÓN, DESPLIEGUE Y MONITOREO CONTINUO"]
        P1["Empaquetamiento y Despliegue (CI/CD)\n- Contenedor Docker reproducible\n- Servicio de Inferencia (API REST / Interfaz Web)"]
        P2["Uso Clínico Asistido (Inferencia)\n- El médico ingresa síntomas del paciente\n- El sistema retorna estado clínico + probabilidad + alerta de caso raro"]
        P3["Monitoreo en Producción\n- Técnico: Latencia, disponibilidad, errores HTTP\n- Modelo: Data Drift, Concept Drift, caída en nivel de confianza"]
        P4["Retroalimentación Médica (Human-in-the-Loop)\n- Confirmación diagnóstica del especialista\n- Captura prioritaria de nuevos casos de enfermedades huérfanas"]
        M4 --> P1 --> P2
        P2 --> P3
        P2 --> P4
        P3 -->|"Disparo por degradación o Drift"| M1
        P4 -->|"Nuevos datos etiquetados y validados"| D2
    end
```

---

## 3. Descripción Detallada de las Etapas del Pipeline

### Etapa 1: Diseño (Comprensión del Problema, Datos y Restricciones)

En esta etapa se establecen las reglas clínicas, éticas y técnicas antes de construir cualquier modelo.

#### A. Tipos de datos disponibles
1. **Datos estructurados (tabulares):** Edad, sexo biológico, signos vitales (temperatura corporal, presión arterial, frecuencia cardíaca, saturación de oxígeno), duración de los síntomas en días, antecedentes familiares y resultados numéricos de laboratorio.
2. **Datos categóricos y codificados:** Presencia/ausencia de síntomas específicos, severidad reportada (leve, moderada, severa) y códigos diagnósticos estandarizados (*CIE-10* o fenotipos *HPO - Human Phenotype Ontology*).
3. **Datos no estructurados (opcional/complementario):** Notas de evolución clínica redactadas por el personal médico en texto libre.

#### B. Restricciones y limitaciones identificadas
- **Desbalance extremo de datos (*Imbalanced Data*):** La proporción entre enfermedades comunes y enfermedades huérfanas puede superar relaciones de $1{,}000:1$, impidiendo el uso de un clasificador plano convencional sin ajustes de costo o arquitectura.
- **Criticidad de los Falsos Negativos:** En el ámbito médico, clasificar como `NO ENFERMO` o `ENFERMEDAD LEVE` a un paciente con una patología aguda o huérfana crónica tiene un alto costo para la vida del paciente. Por tanto, el sistema debe priorizar la **Sensibilidad (*Recall*)**.
- **Explicabilidad (*Explainable AI - XAI*):** Un médico no debe confiar en una "caja negra". El modelo debe acompañar su predicción indicando qué síntomas o variables tuvieron mayor peso en el resultado.
- **Privacidad y regulación médica:** Los datos de pacientes son información sensible protegida por ley (*Habeas Data* en Colombia, *HIPAA* en EE. UU., *GDPR* en Europa). Todo dato debe pasar por procesos estrictos de **anonimización y seudonimización** antes de ingresar al entorno de entrenamiento.
- **Alcance del sistema:** El modelo actúa como una herramienta de **apoyo al diagnóstico médico**, nunca como sustituto del criterio clínico profesional.

---

### Etapa 2: Desarrollo (Ingesta, Modelado y Validación)

En esta fase se transforman los datos clínicos en un modelo validado, trazable y reproducible.

#### A. Fuentes y manejo de datos
- **Fuentes de datos:**
  - Sistemas hospitalarios de Historias Clínicas Electrónicas (HCE) y bases de datos de urgencias/consulta externa (principal fuente para **enfermedades comunes**).
  - Registros nacionales de enfermedades huérfanas (ej. SIVIGILA/INS en Colombia), consorcios multicéntricos y bases de conocimiento médico como *Orphanet* (principal fuente para **enfermedades huérfanas**).
- **Manejo e ingeniería de datos:**
  1. **Limpieza y estandarización:** Unificación de unidades de medida (ej. temperatura en °C), imputación diferenciada de valores faltantes y normalización de términos médicos.
  2. **Tratamiento del desbalance:** Asignación de pesos inversamente proporcionales a la frecuencia de la clase (*Cost-Sensitive Learning*), sobremuestreo sintético cuidadoso (*SMOTE* o generación tabular validada clínicamente) y agrupación jerárquica de patologías.
  3. **Versionamiento de datos:** Cada corte de datos de entrenamiento se versiona (por ejemplo, con herramientas como *DVC* o catálogos de datos) para garantizar **reproducibilidad total**: saber exactamente con qué cohorte de pacientes se entrenó cada versión del modelo.

#### B. Tipos de modelos de Machine Learning propuestos
Dado que el problema exige atender tanto enfermedades comunes como huérfanas, se propone una **arquitectura híbrida en dos niveles**:

| Componente del Modelo | Objetivo Clínico | Algoritmos / Enfoques Recomendados | Justificación Técnica |
| :--- | :--- | :--- | :--- |
| **Nivel 1: Clasificador de Severidad y Enfermedades Comunes** | Clasificar el estado general del paciente (`NO ENFERMO`, `ENFERMEDAD LEVE`, `ENFERMEDAD AGUDA`, `ENFERMEDAD CRÓNICA`) e identificar patologías frecuentes. | Modelos de ensamble basados en árboles (**XGBoost**, **LightGBM**, **CatBoost** o **Random Forest**) con pesos de clase ajustados (*Focal Loss* / *Class Weights*). | Son el estado del arte en datos tabulares clínicos, manejan valores nulos nativamente, requieren menor cómputo y permiten explicabilidad directa mediante valores **SHAP**. |
| **Nivel 2: Detector de Casos Atípicos y Enfermedades Huérfanas** | Detectar patrones de síntomas inusuales o crónicos persistentes que sugieran una enfermedad huérfana cuando el clasificador común presenta alta incertidumbre. | **Detección de Anomalías / Out-of-Distribution** (*Isolation Forest*, *Autoencoders*) combinada con **Few-Shot Learning** (*Prototypical Networks* o búsqueda por similitud vectorial de síntomas frente a perfiles clínicos de enfermedades raras). | Permite identificar enfermedades con muy pocos ejemplos históricos comparando la distancia clínica del paciente frente a casos raros conocidos sin requerir miles de muestras por patología. |

#### C. Estrategia de validación y testeo
1. **Partición estratificada (*Stratified K-Fold Cross-Validation*):** Garantiza que los pocos casos de enfermedades huérfanas se distribuyan equitativamente entre los conjuntos de entrenamiento, validación y prueba, y realizando partición por paciente (*Group Split*) para evitar fuga de datos (*Data Leakage*).
2. **Métricas de evaluación adecuadas (No usar *Accuracy* global):**
   - **Recall (Sensibilidad) por clase:** Crítico para minimizar falsos negativos en estados agudos, crónicos y enfermedades huérfanas.
   - **F1-Score Macro y Ponderado:** Evalúa el equilibrio entre precisión y sensibilidad dando igual importancia a las clases minoritarias (huérfanas) que a las mayoritarias (comunes).
   - **PR-AUC (Área bajo la curva Precisión-Recall):** Métrica estándar de referencia en problemas con alto desbalance de clases.
3. **Pruebas de sesgo y validación clínica:** Revisión de casos borde (*edge cases*) junto con personal médico utilizando gráficos de importancia de variables (*SHAP values*) para verificar que el modelo tome decisiones coherentes con la semiología médica.
4. **Registro de experimentos y modelos (*Experiment Tracking & Model Registry*):** Almacenamiento de hiperparámetros, métricas y artefactos del modelo (ej. en *MLflow*) para promover únicamente los modelos que superen los umbrales mínimos de seguridad clínica.

---

### Etapa 3: Producción (Despliegue, Monitoreo y Reentrenamiento Continuo)

Una vez validado el modelo, se transforma en un servicio de software confiable y accesible para el médico.

#### A. Estrategia de despliegue (*Model Serving*)
- **Contenerización con Docker:** El modelo serializado, sus dependencias exactas y la capa de servicio (API REST en *Flask* o *FastAPI* junto con una interfaz web ligera) se empaquetan en una **imagen de Docker**.
- **Ventaja operativa para el médico:** Permite dos modalidades de operación con el mismo artefacto:
  1. **Ejecución local en el sistema del médico (*Edge / On-Premise*):** Ideal para consultorios o zonas con conectividad limitada, donde el médico levanta el contenedor localmente y consulta predicciones de inmediato.
  2. **Ejecución centralizada en servidor hospitalario o nube:** Escalable mediante orquestadores (como *Kubernetes* o servicios gestionados de contenedores) para atender múltiples consultorios simultáneamente.

#### B. Monitoreo continuo en producción
En aplicaciones médicas, desplegar el modelo no es el final del proceso; es indispensable monitorear tres dimensiones:
1. **Monitoreo de Infraestructura y Servicio:** Tiempo de respuesta de la API (latencia en milisegundos), consumo de CPU/RAM del contenedor y tasa de errores HTTP.
2. **Monitoreo de Datos (*Data Drift*):** Detectar si la distribución de los síntomas o el perfil demográfico de los pacientes cambia con el tiempo (por ejemplo, ante el surgimiento de una nueva epidemia estacional o cambios en los equipos de medición).
3. **Monitoreo del Modelo (*Concept Drift* y Desempeño Clínico):** Supervisar el nivel de confianza/incertidumbre de las predicciones y comparar las predicciones emitidas frente al diagnóstico definitivo confirmado posteriormente por el médico o por pruebas genéticas/de laboratorio.

#### C. Captura de nuevos datos y Reentrenamiento (*Continuous Training - CT*)
- **¿Pueden existir nuevos datos necesarios para reentrenar el modelo?** **Sí, y son fundamentales.**
- **Bucle de retroalimentación (*Active Learning / Human-in-the-Loop*):**
  1. Cuando el médico atiende a un paciente y posteriormente confirma su diagnóstico real (mediante biopsia, panel genético o evolución clínica), registra esa confirmación en el sistema.
  2. Cada nuevo caso confirmado —especialmente de **enfermedades huérfanas** o casos donde el modelo tuvo baja confianza— pasa por el pipeline de anonimización y se incorpora al dataset versionado.
  3. **Disparadores de reentrenamiento (*Retraining Triggers*):** El pipeline de reentrenamiento se ejecuta de forma **programada** (ej. mensual/trimestral) o **por evento** (cuando se acumula un número determinado de nuevos casos de enfermedades huérfanas o cuando el sistema de monitoreo detecta *Data Drift* significativo).
  4. El nuevo modelo candidato se evalúa automáticamente contra el modelo en producción (*Champion vs. Challenger*) y solo lo reemplaza si mejora o mantiene la sensibilidad clínica sin degradar el desempeño en enfermedades comunes.

---

## 4. Insights Técnicos y Clínicos Paso a Paso (Según `mermaid-diagram.svg` y `mermaid-diagram.pdf`)

### Etapa 1: Diseño y Datos (Ingesta y Gobernanza)
- **Paso A1 — Fuentes Clínicas (HCE, Laboratorios, Registros de Enf. Huérfanas):**
  - *Insight MLOps:* Un único hospital rara vez posee suficientes casos de una enfermedad huérfana. Integrar fuentes multicéntricas y registros de enfermedades raras (*Orphanet*, INS) desde el diseño evita que las patologías huérfanas tengan representación cero en el entrenamiento.
- **Paso A2 — Anonimización y Privacidad (HIPAA / Habeas Data):**
  - *Insight MLOps:* En enfermedades huérfanas (donde puede haber solo 5 pacientes en una región), el riesgo de re-identificación indirecta es altísimo. La anonimización automatizada en el pipeline garantiza cumplimiento ético y legal sin frenar la iteración de los científicos de datos.
- **Paso A3 — Ingeniería de Características y Versionamiento de Datos (DVC / Feature Store):**
  - *Insight MLOps:* En medicina regulada es obligatorio responder: *"¿Con qué datos exactos se entrenó el modelo que diagnosticó a este paciente?"*. Versionar los datos con DVC y centralizar las variables en un Feature Store evita el *Training-Serving Skew* (diferencias entre cómo se calculan los síntomas en entrenamiento vs. en el consultorio).

### Etapa 2: Desarrollo y Entrenamiento (Modelado Híbrido)
- **Paso B1 — Balanceo y Estratificación (Pesos de clase / Datos sintéticos / Few-Shot):**
  - *Insight MLOps:* Si se hace una partición aleatoria simple, los pocos casos de enfermedades huérfanas pueden quedar todos fuera del set de validación. Además, penalizar fuertemente el error en clases minoritarias (*Cost-Sensitive Learning*) obliga al algoritmo a no ignorar los casos raros.
- **Paso B2 — Entrenamiento Híbrido (Clasificador Supervisado + Detector de Atípicos / Few-Shot):**
  - *Insight MLOps:* Ningún algoritmo único resuelve bien ambos extremos simultáneamente. La arquitectura híbrida aprovecha el alto volumen de datos en patologías frecuentes y usa aprendizaje por similitud/anomalías cuando el paciente presenta un cuadro clínico atípico o crónico persistente.
- **Paso B3 — Validación Clínica y Técnica (Recall por clase, F1-Macro, PR-AUC, Explicabilidad SHAP):**
  - *Insight MLOps:* Un modelo con 99.5% de *Accuracy* puede tener 0% de sensibilidad en enfermedades huérfanas. En medicina, un Falso Negativo (decir `NO ENFERMO` a un paciente grave o crónico) es el error más costoso; por ello el *Quality Gate* del pipeline exige umbrales mínimos de **Recall** y explicabilidad clínica.
- **Paso B4 — Registro de Experimentos y Modelos (MLflow / Model Registry):**
  - *Insight MLOps:* El *Model Registry* actúa como una "bóveda de auditoría médica": permite hacer *rollback* inmediato a una versión anterior si un modelo nuevo falla en producción, manteniendo trazabilidad completa.

### Etapa 3: Producción y Monitoreo (Despliegue y Mejora Continua)
- **Paso C1 — Empaquetamiento y Despliegue en Contenedores (Docker / API REST / UI Médica):**
  - *Insight MLOps:* El médico no es ingeniero de software y no debe lidiar con instalaciones de Python o conflictos de librerías. Docker garantiza que el servicio corra de forma idéntica tanto en el computador local de un consultorio rural como en un clúster hospitalario en la nube.
- **Paso C2 — Inferencia Asistida al Médico (Predicción + Nivel de Confianza):**
  - *Insight MLOps:* El sistema opera como un *Clinical Decision Support System (CDSS)*: entrega una predicción rápida acompañada de contexto clínico para agilizar el triaje sin reemplazar el juicio del profesional médico.
- **Paso C3 — Monitoreo Continuo (Data Drift, Concept Drift, Latencia, Falsos Negativos):**
  - *Insight MLOps:* Los patrones epidemiológicos cambian con el tiempo (brotes estacionales, nuevas variantes virales o cambios demográficos). Sin monitoreo de *Drift*, un modelo médico se degrada silenciosamente poniendo en riesgo a los pacientes.
- **Paso C4 — Confirmación Diagnóstica del Médico (Human-in-the-Loop):**
  - *Insight MLOps:* Este es el paso más valioso frente a la escasez de datos: convierte al médico en un generador de etiquetas de alta calidad (*Gold Standard*) para los casos raros donde inicialmente existían muy pocos registros.

### Bucles de Retroalimentación Continua (*Continuous Training*)
- **Bucle `C3 -> B1` — Alerta de Degradación (Disparo de Re-entrenamiento por Drift):**
  - *Insight MLOps:* Automatiza la recalibración de pesos y el re-entrenamiento del modelo antes de que la degradación estadística afecte las decisiones clínicas en el consultorio.
- **Bucle `C4 -> A2` — Nuevos Casos, Especialmente Enfermedades Huérfanas (Active Learning):**
  - *Insight MLOps:* Resuelve estructuralmente el problema del enunciado a largo plazo: cada vez que se descubre un nuevo caso de enfermedad huérfana en producción, el sistema aprende de él de forma segura y anónima, haciendo que el modelo sea progresivamente más sabio en patologías raras.

---

## 5. Tabla Resumen del Pipeline MLOps

| Fase del Pipeline | Componentes Clave | Tecnologías de Referencia (Opcionales) | Valor que aporta al problema médico |
| :--- | :--- | :--- | :--- |
| **1. Diseño y Datos** | Ingesta HCE + Orphanet, anonimización, estandarización y versionamiento de datos. | Python, Pandas, DVC, PostgreSQL / Feature Store. | Garantiza privacidad del paciente, trazabilidad de cohortes y calidad de síntomas de entrada. |
| **2. Desarrollo** | Balanceo de clases, modelado híbrido (Comunes + Huérfanas), validación estratificada y explicabilidad. | Scikit-Learn, XGBoost/LightGBM, PyTorch (Few-Shot), SHAP, MLflow. | Evita que las enfermedades huérfanas sean invisibilizadas por las comunes y explica el porqué de cada predicción. |
| **3. Producción** | Empaquetamiento en contenedores, API/UI para el médico, monitoreo de *Drift* y reentrenamiento (*Human-in-the-Loop*). | Docker, Flask / FastAPI, GitHub Actions (CI/CD), Evidently AI / Prometheus. | Permite al médico ejecutar el servicio fácilmente y hace que el modelo aprenda continuamente con cada nuevo caso raro diagnosticado. |
