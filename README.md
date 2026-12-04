# \# Detección de Drift y Gobernanza de Modelos de Machine Learning

# 

# \## Tarea Académica Colaborativa — Unidad II

# 

# \*\*Caso aplicado:\*\* Predicción de incumplimiento crediticio.

# 

# \## 1. Descripción del proyecto

# 

# El presente proyecto desarrolla una estrategia experimental de detección de Data Drift y Concept Drift, monitoreo del desempeño predictivo, reentrenamiento y gobernanza del ciclo de vida de modelos de Machine Learning.

# 

# Se utiliza un dataset sintético de 60,000 registros distribuidos en 12 períodos mensuales, incorporando cambios progresivos en las distribuciones de los datos y en su relación con la variable objetivo.

# 

# \## 2. Tecnologías utilizadas

# 

# \- Python 3.12

# \- Docker y Docker Compose

# \- JupyterLab

# \- Scikit-learn

# \- Pandas y NumPy

# \- SciPy

# \- Matplotlib y Seaborn

# \- MLflow 2.20.3

# \- SQLAlchemy 2.0.38

# \- SQLite

# \- Apache Parquet

# \- Git y GitHub

# 

# \## 3. Estructura del repositorio

# 

# | Carpeta o archivo | Descripción |

# |---|---|

# | datos/ | Dataset sintético en formato CSV y Parquet. |

# | notebooks/ | Código de los laboratorios experimentales. |

# | modelos/ | Modelos entrenados en formato Joblib. |

# | evidencias/ | Gráficos, métricas y resultados experimentales. |

# | documentacion/ | Reportes, metadatos y políticas de gobernanza. |

# | Dockerfile | Configuración de la imagen Docker. |

# | compose.recuperacion.yml | Configuración de JupyterLab y MLflow utilizada durante la recuperación. |

# | requirements.txt | Dependencias de Python. |

# 

# \## 4. Laboratorios desarrollados

# 

# \### Laboratorio 1. Generación del dataset

# 

# \- Generación de 60,000 registros sintéticos.

# \- Implementación de Data Drift y Concept Drift.

# \- Controles de calidad e integridad.

# \- Versionamiento del dataset mediante SHA-256.

# 

# \### Laboratorio 2. Experimentación y entrenamiento

# 

# \- Logistic Regression.

# \- Random Forest.

# \- HistGradientBoosting.

# \- Evaluación de métricas predictivas.

# \- Optimización de umbrales de clasificación.

# \- Selección del modelo Champion.

# 

# \### Laboratorio 3. Registro y versionamiento

# 

# \- MLflow Tracking.

# \- Model Registry.

# \- Model Signature.

# \- Registro de hiperparámetros y métricas.

# \- Asignación del alias Champion.

# 

# \### Laboratorio 4. Monitoreo y detección de Drift

# 

# \- Population Stability Index (PSI).

# \- Prueba Kolmogorov-Smirnov (KS).

# \- Análisis de degradación predictiva.

# \- Brier Score.

# \- Análisis de Concept Drift.

# \- Motor de alertas.

# 

# \### Laboratorio 5. Reentrenamiento y gobernanza

# 

# \- Sliding Window.

# \- Estrategia Champion–Challenger.

# \- Congelamiento del modelo.

# \- Evaluación final independiente.

# \- Motor de aprobación experimental.

# \- Promoción, rollback y roll forward.

# \- Model Card.

# \- Matriz RACI.

# \- Runbook de monitoreo.

# 

# \## 5. Principales resultados

# 

# | Indicador | Resultado |

# |---|---:|

# | Registros sintéticos | 60,000 |

# | Primera detección de drift | Mes 7 |

# | Primer PSI crítico | Mes 8 |

# | Evaluación de reentrenamiento | Mes 9 |

# | Degradación predictiva crítica | Mes 10 |

# | Verificaciones satisfactorias | 66/66 |

# 

# \### Comparación final de modelos

# 

# | Métrica | Champion v1 | Champion v2 |

# |---|---:|---:|

# | Accuracy | 0.789800 | 0.834100 |

# | Precision | 0.863376 | 0.860506 |

# | Recall | 0.868458 | 0.940115 |

# | F1-score | 0.865910 | 0.898551

