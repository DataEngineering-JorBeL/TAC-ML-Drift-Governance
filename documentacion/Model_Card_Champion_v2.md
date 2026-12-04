# Model Card - Incumplimiento Crediticio v2.0

## 1. Identificacion del modelo

- Algoritmo: Logistic Regression
- Version: 2
- Run ID: a76960cd63b74a54aa3bd326c21762c6
- Ambiente: Experimental
- Estado: Promovido experimentalmente

## 2. Proposito y alcance

Estimar la probabilidad de incumplimiento crediticio en un escenario sintetico.

### Usos permitidos

- Investigacion academica
- Experimentacion de Machine Learning
- Evaluacion de Data Drift y Concept Drift
- Demostracion de gobernanza MLOps
- Pruebas de registro, promocion y rollback

### Usos no autorizados

- Aprobacion automatica de creditos reales
- Rechazo automatizado de solicitudes crediticias
- Evaluacion de solvencia de personas reales
- Despliegue productivo sin validacion independiente

## 3. Datos y metodologia

- Dataset sintetico: 60,000 registros.
- Entrenamiento: M6-M9, 20,000 registros.
- Validacion: M10, 5,000 registros.
- Prueba final: M11-M12, 10,000 registros.
- Estrategia: Sliding Window.

## 4. Configuracion tecnica

- Pipeline: StandardScaler + Logistic Regression.
- Umbral: 0.3

## 5. Resultados de evaluacion

| Metrica | Validacion M10 | Prueba M11-M12 |
|---|---:|---:|
| accuracy | 0.762200 | 0.834100 |
| precision | 0.748361 | 0.860506 |
| recall | 0.895634 | 0.940115 |
| f1 | 0.815401 | 0.898551 |
| auc_roc | 0.839357 | 0.844711 |
| average_precision | 0.875635 | 0.946582 |
| brier_score | 0.165300 | 0.137830 |

## 6. Impacto organizacional

- incumplimientos_adicionales_detectados: 560.0000
- reduccion_falsos_negativos_porcentaje: 54.4747
- falsos_positivos_adicionales: 117.0000
- errores_clasificacion_evitados: 443.0000
- variacion_precision: -0.0029

## 7. Monitoreo

- Referencia de Data Drift: M6-M9.
- Linea base predictiva: M10.
- Frecuencia de monitoreo: mensual.
- Las metricas predictivas requieren etiquetas reales.
- La linea base es provisional y experimental.

## 8. Gobernanza y responsabilidades

- Decision: GOV-DRIFT-001.
- Aprobacion exclusivamente experimental.
- Las decisiones de produccion requieren aprobacion humana independiente.

## 9. Continuidad operativa

- Champion activo: version 2.
- Version de recuperacion: version 1.
- Rollback funcional verificado.

## 10. Limitaciones y riesgos

- Dataset completamente sintetico.
- Data Drift y Concept Drift disenados de forma controlada.
- Prevalencia elevada de incumplimiento en M11 y M12.
- No se evaluaron formalmente sesgos ni equidad.
- Disponibilidad retrospectiva de etiquetas.
- El mecanismo generador favorece potencialmente a Logistic Regression.
- M11 y M12 utilizados para la decision de promocion.
- No existe autorizacion para decisiones crediticias reales.
- No se implemento un endpoint de produccion.
- La auditoria JSONL local no es inmutable.

## 11. Documentos complementarios

- Matriz_RACI_ML.csv
- Runbook_Monitoreo_ML.csv
- politica_monitoreo_v2.json
- decision_gobernanza_v2.json
- auditoria_promocion_modelos.jsonl

**No autorizado para decisiones crediticias reales.**