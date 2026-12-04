# Detección de Drift y Gobernanza de Modelos de Machine Learning

## Tarea Académica Colaborativa — Unidad II

**Caso aplicado:** Predicción de incumplimiento crediticio.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Docker](https://img.shields.io/badge/Docker-Container-2496ED)
![MLflow](https://img.shields.io/badge/MLflow-2.20.3-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.6.1-green)
![JupyterLab](https://img.shields.io/badge/JupyterLab-4.3.5-orange)
![Estado](https://img.shields.io/badge/Estado-Completado-success)
![Dataset](https://img.shields.io/badge/Dataset-Sintetico-blue)

---

## 1. Descripción del proyecto

El presente proyecto desarrolla una estrategia experimental de detección de Data Drift y Concept Drift, monitoreo del desempeño predictivo, reentrenamiento y gobernanza del ciclo de vida de modelos de Machine Learning.

Se utiliza un dataset sintético de 60,000 registros distribuidos en 12 períodos mensuales, incorporando cambios progresivos en las distribuciones de los datos y en su relación con la variable objetivo.

El proyecto integra los conocimientos desarrollados durante la Unidad II, relacionados con experimentación, entrenamiento, despliegue experimental, monitoreo, mantenimiento y gobernanza de modelos de Machine Learning.

---

## 2. Objetivos

### Objetivo general

Implementar una estrategia experimental de detección de drift y gobernanza de modelos de Machine Learning en entornos de datos dinámicos.

### Objetivos específicos

- Generar un dataset sintético con cambios controlados.
- Entrenar y comparar diferentes modelos de clasificación.
- Registrar y versionar modelos mediante MLflow.
- Identificar cambios en las distribuciones de los datos.
- Detectar la degradación del desempeño predictivo.
- Implementar una estrategia de reentrenamiento.
- Evaluar la estrategia Champion–Challenger.
- Establecer políticas de gobernanza y monitoreo.
- Validar mecanismos de promoción y rollback.

---

## 3. Tecnologías utilizadas

| Tecnología | Versión | Finalidad |
|---|---|---|
| Python | 3.12 | Lenguaje de programación |
| Docker | — | Contenedorización |
| Docker Compose | — | Orquestación del entorno local |
| JupyterLab | 4.3.5 | Experimentación |
| Scikit-learn | 1.6.1 | Machine Learning |
| Pandas | 2.2.3 | Procesamiento de datos |
| NumPy | 1.26.4 | Procesamiento numérico |
| SciPy | 1.15.2 | Pruebas estadísticas |
| Matplotlib | 3.10.1 | Visualización |
| Seaborn | 0.13.2 | Visualización estadística |
| MLflow | 2.20.3 | Seguimiento y versionamiento |
| SQLAlchemy | 2.0.38 | Acceso a base de datos |
| SQLite | — | Almacenamiento de metadatos MLflow |
| PyArrow | 19.0.1 | Procesamiento de archivos Parquet |
| Joblib | 1.4.2 | Serialización de modelos |
| Openpyxl | 3.1.5 | Generación de reportes Excel |
| Git y GitHub | — | Control de versiones y colaboración |

---

## 4. Arquitectura conceptual

```mermaid
flowchart TD
    A[Generacion de datos sinteticos] --> B[Validacion y calidad de datos]
    B --> C[Entrenamiento de modelos]
    C --> D[Evaluacion y seleccion Champion]
    D --> E[MLflow Tracking y Model Registry]
    E --> F[Monitoreo de datos y modelos]
    F --> G{Drift o degradacion}
    G -->|No| F
    G -->|Si| H[Evaluacion de reentrenamiento]
    H --> I[Entrenamiento Challenger]
    I --> J[Evaluacion Champion vs Challenger]
    J --> K{Cumple criterios de gobernanza}
    K -->|No| F
    K -->|Si| L[Promocion experimental del modelo]
    L --> M[Validacion y prueba de rollback]
    M --> F
```

La arquitectura representa el ciclo de vida experimental del modelo y la estrategia de monitoreo propuesta.

---

## 5. Estructura del repositorio

```text
TAC_MachineLearning/
│
├── datos/
│   ├── clientes_crediticios_v1.csv
│   └── clientes_crediticios_v1.parquet
│
├── notebooks/
│   ├── 01_Generacion_Dataset_Crediticio.ipynb
│   ├── 02_Experimentacion_Entrenamiento_Modelos.ipynb
│   ├── 02_Recuperacion_Entrenamiento.ipynb
│   ├── 03_Registro_Versionamiento_MLflow.ipynb
│   ├── 04_Monitoreo_Deteccion_Drift.ipynb
│   └── 05_Reentrenamiento_Champion_Challenger.ipynb
│
├── modelos/
│   ├── logistic_regression_v1.joblib
│   ├── random_forest_v1.joblib
│   ├── histgradientboosting_v1.joblib
│   └── logistic_regression_challenger_v2.joblib
│
├── documentacion/
├── evidencias/
│
├── Dockerfile
├── docker-compose.yml
├── compose.recuperacion.yml
├── requirements.txt
├── .gitignore
└── README.md
```

| Componente | Descripción |
|---|---|
| datos | Dataset sintético en CSV y Parquet |
| notebooks | Código de los cinco laboratorios |
| modelos | Modelos entrenados y serializados |
| documentacion | Reportes, metadatos y gobernanza |
| evidencias | Gráficos, métricas y resultados |
| Dockerfile | Configuración de la imagen Docker |
| docker-compose.yml | Configuración original del entorno |
| compose.recuperacion.yml | Configuración del entorno recuperado |
| requirements.txt | Dependencias de Python |
| .gitignore | Exclusión de archivos locales |
| README.md | Documentación general del proyecto |

---

## 6. Dataset experimental

El dataset fue generado mediante técnicas de simulación estadística, utilizando una semilla aleatoria de 42 para favorecer la reproducibilidad.

| Característica | Valor |
|---|---|
| Tipo de datos | Sintéticos |
| Total de registros | 60,000 |
| Períodos mensuales | 12 |
| Registros por mes | 5,000 |
| Variables predictoras | 8 |
| Variable objetivo | es_incumplimiento |
| Tipo de problema | Clasificación binaria |
| Semilla aleatoria | 42 |
| Formatos | CSV y Parquet |

### Descarga del dataset

- [Dataset en formato CSV](datos/clientes_crediticios_v1.csv)
- [Dataset en formato Parquet](datos/clientes_crediticios_v1.parquet)
- [Metadatos del dataset](documentacion/dataset_v1_metadata.json)

### Variables del dataset

| Variable | Descripción |
|---|---|
| cliente_id | Identificador sintético de la observación |
| mes | Período mensual |
| ingreso_mensual | Ingreso mensual |
| deuda_total | Deuda acumulada |
| cuota_mensual | Cuota mensual |
| ratio_endeudamiento | Relación entre cuota e ingreso |
| atrasos_6m | Atrasos durante los últimos seis meses |
| antiguedad_laboral_meses | Antigüedad laboral |
| creditos_activos | Cantidad de créditos activos |
| utilizacion_credito | Proporción de crédito utilizado |
| es_incumplimiento | Variable objetivo binaria |

### Distribución temporal

| Período | Registros | Finalidad |
|---|---:|---|
| Meses 1 al 4 | 20,000 | Entrenamiento inicial |
| Mes 5 | 5,000 | Validación inicial |
| Mes 6 | 5,000 | Monitoreo estable |
| Meses 7 al 10 | 20,000 | Monitoreo de drift |
| Meses 11 y 12 | 10,000 | Evaluación final |
| Total | 60,000 | Dataset completo |

### Diseño experimental del drift

![Diseño experimental](evidencias/01_diseno_drift_gradual.png)

### Evolución de la tasa de incumplimiento

![Tasa de incumplimiento](evidencias/07_evolucion_tasa_incumplimiento.png)

---

## 7. Laboratorios desarrollados

### Laboratorio 1. Generación del dataset crediticio

[Ver notebook del Laboratorio 1](notebooks/01_Generacion_Dataset_Crediticio.ipynb)

Actividades:

- Generación de 60,000 registros sintéticos.
- Diseño de cambios graduales en los datos.
- Simulación de Data Drift.
- Simulación de Concept Drift.
- Validación de calidad de datos.
- Generación de archivos CSV y Parquet.
- Verificación de integridad mediante SHA-256.
- Generación de metadatos y evidencias.

### Laboratorio 2. Experimentación y entrenamiento

[Ver notebook original](notebooks/02_Experimentacion_Entrenamiento_Modelos.ipynb)

[Ver notebook de recuperación](notebooks/02_Recuperacion_Entrenamiento.ipynb)

Modelos evaluados:

- Dummy Classifier.
- Logistic Regression.
- Random Forest.
- HistGradientBoosting.

Métricas utilizadas:

- Accuracy.
- Precision.
- Recall.
- F1-score.
- AUC-ROC.
- Average Precision.
- Matriz de confusión.

También se realizó la optimización de los umbrales de clasificación y la selección del modelo Champion.

El modelo seleccionado fue Logistic Regression.

### Laboratorio 3. Registro y versionamiento mediante MLflow

[Ver notebook del Laboratorio 3](notebooks/03_Registro_Versionamiento_MLflow.ipynb)

Actividades:

- Registro de experimentos.
- Registro de hiperparámetros.
- Registro de métricas.
- Registro de artefactos.
- Model Signature.
- Model Registry.
- Versionamiento de modelos.
- Asignación del alias Champion.
- Trazabilidad experimental.

### Laboratorio 4. Monitoreo y detección de drift

[Ver notebook del Laboratorio 4](notebooks/04_Monitoreo_Deteccion_Drift.ipynb)

Técnicas utilizadas:

- Population Stability Index (PSI).
- Prueba Kolmogorov-Smirnov (KS).
- Corrección de Bonferroni.
- Monitoreo de métricas predictivas.
- Brier Score.
- Brier Skill Score.
- Comprobación controlada de Concept Drift.
- Motor integrado de alertas.

#### Umbrales de PSI

| Valor PSI | Interpretación |
|---|---|
| PSI menor a 0.10 | Distribución estable |
| PSI desde 0.10 y menor a 0.25 | Advertencia |
| PSI igual o superior a 0.25 | Drift crítico |

Estos umbrales corresponden a la política experimental adoptada para el proyecto.

#### Mapa de calor PSI

![Mapa de calor PSI](evidencias/25_mapa_calor_psi.png)

#### Evolución del desempeño predictivo

![Métricas del Champion](evidencias/35_evolucion_metricas_champion.png)

### Laboratorio 5. Reentrenamiento y gobernanza

[Ver notebook del Laboratorio 5](notebooks/05_Reentrenamiento_Champion_Challenger.ipynb)

Actividades:

- Reentrenamiento mediante Sliding Window.
- Implementación de la estrategia Champion–Challenger.
- Optimización del umbral de clasificación.
- Congelamiento del modelo Challenger.
- Evaluación sobre períodos reservados.
- Validación de criterios predictivos.
- Validación de criterios de gobernanza.
- Registro de una nueva versión en MLflow.
- Promoción experimental del modelo.
- Prueba de rollback.
- Prueba de roll forward.
- Elaboración del Model Card.
- Elaboración de la matriz RACI.
- Elaboración del Runbook de monitoreo.
- Actualización de la política de monitoreo.

---

## 8. Resultados de detección de drift

| Período | Resultado |
|---|---|
| Mes 6 | Comportamiento estable |
| Mes 7 | Primeras señales de drift |
| Mes 8 | Primera variable con PSI crítico |
| Mes 9 | Activación de evaluación de reentrenamiento |
| Mes 10 | Degradación predictiva según la política experimental |
| Meses 11 y 12 | Evaluación final Champion–Challenger |

### Evolución mensual del PSI

![Evolución mensual PSI](evidencias/26_evolucion_mensual_psi.png)

### Comprobación controlada del Concept Drift

![Concept Drift](evidencias/43_comprobacion_controlada_concept_drift.png)

### Comparación entre riesgo observado y estimado

![Riesgo observado y estimado](evidencias/42_riesgo_observado_vs_estimado.png)

---

## 9. Resultados del reentrenamiento

La evaluación final se realizó utilizando los registros de los meses 11 y 12, reservados durante el entrenamiento y la selección del umbral.

| Métrica | Champion v1 | Challenger v2 |
|---|---:|---:|
| Accuracy | 0.789800 | 0.834100 |
| Precision | 0.863376 | 0.860506 |
| Recall | 0.868458 | 0.940115 |
| F1-score | 0.865910 | 0.898551 |
| AUC-ROC | 0.796473 | 0.844711 |
| Average Precision | 0.927619 | 0.946582 |
| Brier Score | 0.200268 | 0.137830 |
| Umbral de clasificación | 0.25 | 0.30 |

### Comparación del AUC-ROC

![Champion vs Challenger](evidencias/60_evolucion_auc_champion_challenger.png)

### Matrices de confusión finales

![Matrices de confusión](evidencias/64_matrices_confusion_final.png)

### Principales mejoras

| Indicador | Resultado |
|---|---:|
| Incremento del AUC-ROC | 4.82 puntos porcentuales |
| Incremento del Recall | 7.17 puntos porcentuales |
| Reducción del Brier Score | 31.18% |
| Reducción de falsos negativos | 54.47% |
| Incumplimientos adicionales detectados | 560 |
| Reducción de errores totales | 443 |
| Verificaciones experimentales satisfactorias | 66/66 |

La mejora del Recall estuvo acompañada de una ligera reducción de Precision y un incremento de 117 falsos positivos.

Los resultados corresponden exclusivamente al escenario sintético evaluado y no representan beneficios económicos comprobados en una entidad financiera real.

---

## 10. Gobernanza del modelo

Se estableció una estrategia experimental de gobernanza que comprende:

- Control de versiones.
- Trazabilidad de experimentos.
- Validación de modelos.
- Criterios de promoción.
- Gestión de riesgos.
- Definición de responsabilidades.
- Auditoría de decisiones.
- Monitoreo periódico.
- Reentrenamiento controlado.
- Rollback del modelo.

### Roles considerados

| Rol | Responsabilidad principal |
|---|---|
| Data Engineer | Calidad, disponibilidad e integridad de datos |
| Data Scientist | Entrenamiento y evaluación de modelos |
| MLOps Engineer | Versionamiento y operación de modelos |
| Model Risk Validator | Validación independiente |
| Model Owner | Responsabilidad y aprobación del modelo |
| Auditor | Revisión de trazabilidad y controles |

### Estado final experimental

| Modelo | Versión | Estado final |
|---|---|---|
| Logistic Regression | v1 | Previous Champion |
| Logistic Regression | v2 | Champion |

La aprobación corresponde a una simulación experimental de los criterios de gobernanza y no a una autorización formal emitida por responsables de una organización real.

---

## 11. Instalación y reproducción

### Requisitos previos

- Git.
- Docker Desktop.
- Docker Compose.
- Conexión a Internet para descargar dependencias.
- Espacio de almacenamiento suficiente.

### Paso 1. Clonar el repositorio

Desde GitHub, seleccionar:

Code → HTTPS → Copiar URL

Ejecutar:

```bash
git clone URL_DEL_REPOSITORIO
```

Ingresar a la carpeta clonada.

### Paso 2. Verificar Docker

```bash
docker --version
docker compose version
```

### Paso 3. Verificar si existe la imagen Docker

```bash
docker images tac-ml-python
```

La imagen utilizada durante el desarrollo fue:

```text
tac-ml-python:1.0
```

Si no existe, revisar el Dockerfile y las dependencias antes de construirla.

La carpeta wheelhouse no se encuentra incluida en el repositorio. Si el Dockerfile utiliza dicha carpeta para una instalación sin conexión, será necesario disponer de las dependencias o adaptar la instalación para utilizar requirements.txt.

### Paso 4. Iniciar los contenedores

Cuando la imagen Docker esté disponible, ejecutar:

```bash
docker compose -f compose.recuperacion.yml up -d
```

### Paso 5. Verificar los contenedores

```bash
docker ps
```

Los contenedores utilizados durante el desarrollo son:

| Contenedor | Servicio |
|---|---|
| tac-jupyter | JupyterLab |
| tac-mlflow | MLflow |

### Paso 6. Acceder a JupyterLab

Dirección:

http://localhost:8888/lab

Para obtener el token de acceso:

```bash
docker exec tac-jupyter jupyter server list
```

### Paso 7. Acceder a MLflow

Dirección:

http://localhost:5000

### Paso 8. Ejecutar los notebooks

Orden recomendado:

1. 01_Generacion_Dataset_Crediticio.ipynb
2. 02_Recuperacion_Entrenamiento.ipynb
3. 03_Registro_Versionamiento_MLflow.ipynb
4. 04_Monitoreo_Deteccion_Drift.ipynb
5. 05_Reentrenamiento_Champion_Challenger.ipynb

El notebook 02_Experimentacion_Entrenamiento_Modelos.ipynb se conserva como antecedente del desarrollo original.

Si se reutiliza el dataset proporcionado, puede omitirse su regeneración previa verificación de los archivos y metadatos requeridos.

### Consideraciones importantes

- Ejecutar los notebooks respetando el orden establecido.
- Utilizar una instancia independiente de MLflow.
- No reutilizar un Model Registry que ya contenga versiones incompatibles.
- Los identificadores Run ID serán diferentes en cada nueva ejecución.
- Los notebooks 03 y 05 modifican el estado del Model Registry.
- Evitar ejecutar nuevamente las operaciones de promoción sin verificar el estado previo.
- La base de datos local de MLflow no se incluye en GitHub.
- La imagen Docker exportada tampoco se incluye en el repositorio.

---

## 12. Documentación y evidencias

### Reportes experimentales

- [Reporte de generación del dataset](documentacion/Reporte_Experimental_Dataset_v1.xlsx)
- [Reporte de experimentación de modelos](documentacion/Reporte_Experimental_Modelos_v1.xlsx)
- [Reporte de monitoreo](documentacion/Reporte_Experimental_Monitoreo_v1.xlsx)
- [Reporte experimental final](documentacion/Reporte_Experimental_Final_TAC.xlsx)
- [Resumen experimental final](documentacion/Resumen_Experimental_Final_TAC.json)

### Documentación de gobernanza

- [Model Card Champion v2](documentacion/Model_Card_Champion_v2.md)
- [Model Card en formato JSON](documentacion/Model_Card_Champion_v2.json)
- [Matriz RACI](documentacion/Matriz_RACI_ML.csv)
- [Runbook de monitoreo](documentacion/Runbook_Monitoreo_ML.csv)
- [Política de monitoreo](documentacion/politica_monitoreo_v2.json)
- [Política de reentrenamiento](documentacion/politica_reentrenamiento_v1.json)
- [Decisión experimental de gobernanza](documentacion/decision_gobernanza_v2.json)
- [Auditoría de promoción](documentacion/auditoria_promocion_modelos.jsonl)
- [Inventario de evidencias](documentacion/Inventario_Evidencias_TAC.csv)

---

## 13. Limitaciones del proyecto

- Los datos utilizados son completamente sintéticos.
- La distribución de incumplimiento fue modificada intencionalmente.
- El mecanismo de generación de la variable objetivo puede favorecer a Logistic Regression.
- No se utilizaron datos financieros reales.
- No se realizó una evaluación formal de equidad algorítmica.
- El monitoreo se efectuó sobre períodos históricos simulados.
- La disponibilidad de etiquetas se simplificó para la experimentación.
- No se implementó un servicio de monitoreo continuo en producción.
- Los resultados finales se utilizaron para la decisión experimental de promoción.
- No se dispone de una evaluación prospectiva posterior a la promoción.
- Las aprobaciones y responsabilidades fueron simuladas.
- La auditoría local no constituye un registro inmutable.

El proyecto tiene fines exclusivamente académicos y no debe utilizarse para tomar decisiones crediticias reales.

---

## 14. Conclusiones

La experimentación permitió comprobar que el desempeño de un modelo de Machine Learning puede degradarse cuando cambian las características de los datos y su relación con la variable objetivo.

La incorporación de mecanismos de monitoreo estadístico y predictivo permitió identificar señales tempranas de drift, evaluar la necesidad de reentrenamiento y establecer criterios para la promoción experimental de una nueva versión.

La estrategia Champion–Challenger permitió mejorar la capacidad predictiva del modelo en el escenario simulado, mientras que MLflow facilitó el seguimiento de experimentos, el versionamiento y la trazabilidad.

Finalmente, la gobernanza constituye un componente fundamental para mantener la utilidad, confiabilidad y control de los modelos durante su ciclo de vida.

---

## 15. Referencias bibliográficas

- Nogare, D., & Silveira, I. F. (2024). Experimentation, deployment and monitoring machine learning models: Approaches for applying MLOps. https://arxiv.org/abs/2408.11112

- Shankar, S., Garcia, R., Hellerstein, J. M., & Parameswaran, A. G. (2024). We have no idea how models will behave in production until production: How engineers operationalize machine learning. https://doi.org/10.1145/3653697

- Gill, N., Mathur, A., & Conde, M. V. (2022). A brief overview of AI governance for responsible machine learning systems. https://arxiv.org/abs/2211.13130

- Omar, R., Bogner, J., Leest, J., Stoico, V., Lago, P., & Muccini, H. (2024). How to sustainably monitor ML-enabled systems? Accuracy and energy efficiency tradeoffs in concept drift detection. https://arxiv.org/abs/2404.19452

### Documentación técnica

- Python: https://docs.python.org/
- Scikit-learn: https://scikit-learn.org/
- MLflow: https://mlflow.org/docs/
- Docker: https://docs.docker.com/
- JupyterLab: https://jupyterlab.readthedocs.io/

---

## 16. Colaboración

Este repositorio fue creado para facilitar la revisión, reproducción y mejora colaborativa del trabajo académico.

Los integrantes pueden:

- Revisar los notebooks.
- Descargar el dataset.
- Verificar los resultados experimentales.
- Revisar las evidencias.
- Proponer mejoras en el código.
- Complementar la documentación.
- Crear ramas de desarrollo.
- Presentar Pull Requests.

---

**Proyecto académico de Ingeniería de Datos y Machine Learning — 2026**

**Finalidad:** Aprendizaje, experimentación y aplicación de buenas prácticas de MLOps y gobernanza de inteligencia artificial.