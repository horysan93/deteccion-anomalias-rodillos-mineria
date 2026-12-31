# Mantenimiento predictivo en rodillos de cinta transportadora (Beta)

> **Versión beta.** El flujo de calidad de datos, análisis exploratorio y primer modelo funciona de punta a punta. Falta el reporte final, y los modelos y variables todavía se están refinando.

## Objetivo

Anticipar condiciones de riesgo en los rodillos de una cinta transportadora, para que mantenimiento sepa cuáles revisar primero y antes de que ocurra una detención no programada.

## Foco de esta versión

Anticipar, con 2 horas de margen, que un rodillo que hoy está bajo 40 °C alcance esa temperatura.

El umbral de 40 °C es un supuesto basado en los datos, no validado con criterios de mantenimiento o del fabricante.

## Datos

- Telemetría de 55 de 60 rodillos, del 12 de enero al 17 de febrero de 2026 (55.638 registros).
- Variables: temperaturas, aceleración radial y axial, audio, rpm, voltaje y alertas del sistema.
- Hay vacíos entre el 24 y 29 de enero y entre el 6 y 11 de febrero.
- **Grupo A** (rodillos 1 a 30) tiene datos desde el 12 de enero; **grupo B** (31 a 60), desde el 30 de enero.

Los datos fueron modificados y **no se incluyen** en el repositorio. Las conclusiones solo aplican a esta muestra.

## Estructura

| Notebook | Contenido |
|---|---|
| `01_calidad_datos.ipynb` | Duplicados, identificadores, cobertura, valores anómalos y tabla limpia |
| `02_EDA.ipynb` | Cadencia, alertas y umbrales, grupos, ciclo diario, correlaciones y resumen por rodillo |
| `03_deteccion.ipynb` | Variables, separación temporal, modelos y evaluación |

## Principales hallazgos

- **Las alertas del sistema no son consistentes en el tiempo.** La proporción de lecturas sobre el umbral que generó alerta pasa de casi 0% a casi 100%. Por eso el objetivo se define sobre las mediciones y no sobre las alertas.
- **La temperatura tiene un ciclo diario marcado**, con máximos al final de la tarde. Un corte de 35 °C refleja principalmente la hora.
- **El grupo A vibra cerca del doble que el B.**
- **Temperatura y vibración son señales independientes**, así que se deben monitorear por separado.
- **Un sensor de temperatura probablemente está fallando** (rodillo 39) y sus valores se anularon.

## Modelos y resultados

Se comparan regresión logística (con y sin información de los rodillos vecinos del mismo segmento), boosting de scikit-learn, Random Forest, XGBoost y LightGBM, contra una referencia que usa solo temperatura y hora.

Separación temporal actual: entrenamiento del 12 de enero al 1 de febrero, validación del 2 al 5 de febrero y prueba del 12 al 17 de febrero.

| Modelo | PR-AUC validación | PR-AUC prueba | Precisión | Episodios anticipados |
|---|---|---|---|---|
| Referencia | 0,622 | 0,81 | 52% | 88% |
| Logística + segmento | 0,631 | 0,84 | 70% | 82% |
| Random Forest (elegido) | 0,671 | 0,82 | 79% | 75% |

La precisión y los episodios se miden en prueba (162 episodios), con un punto de corte fijado en validación para cada modelo.

Random Forest gana en validación, pero **la ventaja no se mantiene claramente en prueba** y la referencia simple es muy competitiva. Ese es el principal punto a mejorar.

## Limitaciones

- Periodo corto, con vacíos, y validación de solo 4 días.
- El periodo de prueba es más caluroso que los anteriores.
- El grupo B tiene pocos días de entrenamiento.
- Un rodillo que oscila alrededor de 40 °C cuenta como varios episodios.

## Próximos pasos

1. **Nueva separación por periodos con información:**

   | Etapa | Periodo | Grupos |
   |---|---|---|
   | Entrenamiento | 12 al 23 de enero | Solo A |
   | Validación | 30 de enero al 5 de febrero | A y B |
   | Prueba | 12 al 17 de febrero | A y B |

   Esto permite medir si lo aprendido en A sirve para B, un grupo que el modelo no conoce.

2. **Feature engineering** para incorporar las dinámicas entre variables: tendencias, variabilidad, interacciones entre temperatura, aceleración, rpm y voltaje, y comparación con los rodillos vecinos.
3. **Aceleraciones:** incorporar las variables asociadas a las alertas de aceleración radial y axial.
4. **Refinar los modelos:** ajuste de hiperparámetros, elección del punto de corte según el costo de cada error y priorización de rodillos.

5. **Reporte final:** un documento breve para un gerente de mantenimiento, con los hallazgos, los rodillos prioritarios y las recomendaciones operativas.
6. **Presentación y orden del repositorio:** resumen visual de resultados, funciones compartidas entre notebooks y documentación de los datos.

## Cómo reproducirlo

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn xgboost lightgbm jupyter
```

Se necesita la base SQLite en `data/rollers.sqlite3`, con las tablas `units`, `device_messages` y `roller_states`. Los notebooks se ejecutan en orden: 01, 02 y 03.
