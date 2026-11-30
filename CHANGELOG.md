# CHANGELOG

Cambios entre la propuesta original del pipeline ([`propuesta-v1/`](propuesta-v1/), semana 1) y la versión 2 descrita en el [README](README.md). Las referencias entre paréntesis (E0, T1, S1…) apuntan a la sección del README donde se detalla cada cambio.

La versión 1 respondía a un enunciado que pedía un panorama general con tecnologías opcionales. La versión 2 toma decisiones concretas: dimensiona el problema, elige una tecnología por necesidad, justifica las descartadas y declara sus suposiciones.

## Agregado

| Elemento | Por qué |
| :--- | :--- |
| Problema cuantificado (sección 1) y suposiciones explícitas: globales (S1–S7) y por etapa. | La versión 1 no dimensionaba usuarios, datos ni carga; sin eso no se puede justificar qué tecnología sobra y cuál falta. |
| Criterios de éxito con umbrales concretos (E0). | La versión 1 hablaba de "umbrales mínimos de seguridad clínica" sin cifras. |
| Validación de datos con zona de cuarentena (E3). | Detiene los lotes corruptos antes de que lleguen al modelo; el mismo esquema valida las peticiones al servicio. |
| CI/CD descrito en detalle: pruebas, *staging*, aprobación manual e infraestructura como código (E8). | La versión 1 solo nombraba GitHub Actions. |
| Orquestación con 4 flujos definidos (T1). | La versión 1 no explicaba qué dispara cada proceso ni cómo se encadena. |
| Nube concreta (AWS), contenedores por proceso y costo mensual estimado (sección 5). | La versión 1 decía "nube o servidor hospitalario" sin proveedor, servicios ni costo. |
| Resumen ejecutivo con la decisión Go/No-Go. | El documento está dirigido a un equipo que debe decidir si lo implementa. |
| Quinto estado clínico, `ENFERMEDAD TERMINAL`. | Lo incorporó el prototipo en la Unidad 2; la propuesta se alinea con él. |
| Calibración de probabilidades (E5). | La confianza que ve el médico debe corresponder a la realidad. |
| Equidad entre subgrupos como criterio que bloquea el paso a producción, medida con Fairlearn (E6). | La versión 1 mencionaba "pruebas de sesgo" sin criterio de decisión. |
| Aprobación de un médico validador antes de cada cambio de modelo (E6, T1). | En la versión 1 el *champion* se reemplazaba de forma automática. |
| Archivo `champion.json` en S3 para servir el modelo (E7). | El servicio no depende de que el registro de modelos esté encendido, lo que permite apagarlo fuera de uso y reducir su costo. |

## Cambiado

| Versión 1 | Versión 2 | Por qué |
| :--- | :--- | :--- |
| *Few-shot learning* (redes prototípicas) o *autoencoders* para las enfermedades huérfanas. | Similitud con los perfiles de síntomas HPO de Orphanet (E5). | No requiere casos de entrenamiento, ni GPU, ni experiencia en *deep learning*. |
| XGBoost, LightGBM, CatBoost o Random Forest. | Solo LightGBM (E5). | Una decisión en lugar de una lista de opciones; LightGBM es más rápido en CPU con desempeño similar. |
| Validación cruzada estratificada (*Stratified K-Fold*). | Partición temporal, con todas las consultas de un paciente en el mismo conjunto (E5). | Simula pacientes futuros y evita la fuga de datos. |
| Anonimización genérica (HIPAA, GDPR, Habeas Data). | Seudónimo HMAC calculado en el hospital, k-anonimato y Ley 1581 de 2012 (E2, S4). | Concreto y aplicable a la regulación colombiana. |
| API en Flask o FastAPI. | Flask con Gunicorn (E9). | Continuidad con el prototipo; a esta escala FastAPI no justifica reescribir el servicio. |
| Kubernetes o "servicios gestionados de contenedores". | Amazon ECS Fargate (E9). | Kubernetes es sobredimensionado para un servicio de 2 a 4 tareas. |
| Evidently AI o Prometheus. | Evidently AI y Amazon CloudWatch (E10). | Prometheus habría que operarlo; CloudWatch ya recoge las métricas del servicio. |
| Monitoreo en 3 dimensiones, sin umbrales. | 4 capas con umbrales y acciones, tipos de *concept drift*, análisis de causa raíz y dashboards por audiencia (E10). | Cada alerta dice qué hacer. |
| La confirmación del médico se usaba directamente como etiqueta. | Solo los diagnósticos confirmados entrenan; la respuesta del médico se usa para monitorear (E11). | Las respuestas del médico están sesgadas y pueden crear un ciclo de retroalimentación. |
| Diagrama en archivos SVG y PDF aparte. | Diagrama Mermaid dentro del README (sección 3). | Una sola fuente, versionada junto al texto. |

## Eliminado

| Elemento | Por qué |
| :--- | :--- |
| Feature Store. | Se reemplaza por un paquete de características compartido entre entrenamiento y servicio (E4); no hay varios equipos ni consultas en línea de características históricas. |
| SMOTE. | Genera pacientes sintéticos con combinaciones de síntomas que pueden ser clínicamente imposibles; se usan pesos por clase (E5). |
| LIME. | Sus explicaciones son aproximadas e inestables entre ejecuciones; SHAP basta (E6). |
| NLP sobre las notas clínicas. | Pasa a evolución futura: esta versión trabaja con datos estructurados (S2, sección 1). |
| PyTorch. | Ya no hay componentes de *deep learning*. |
| PostgreSQL. | S3 con archivos Parquet cubre el almacenamiento de datos (E1). |
| Sección "Insights paso a paso". | Repetía las etapas; su contenido quedó en la justificación de cada una. |

## Bonus: repositorio de ejemplo

Se revisó el repositorio de referencia del curso ([avila196/mlops-sample](https://github.com/avila196/mlops-sample)), que usa Apache Airflow y Apache Spark. Se adoptó su enfoque de procesos por etapas orquestados y programados, pero no esas dos tecnologías: con 1 a 2 millones de registros y un equipo de 3 personas, Spark y Airflow agregarían costo y operación sin beneficio (E1, T1).
