# Mantenimiento predictivo en rodillos de cinta transportadora (Beta)

> **Versión beta.** El flujo de calidad de datos, análisis exploratorio y primer modelo funciona de punta a punta. Falta el reporte final, y los modelos y variables todavía se están refinando.

## Objetivo

Anticipar condiciones de riesgo en los rodillos de una cinta transportadora, para que mantenimiento sepa cuáles revisar primero y antes de que ocurra una detención no programada.

## Foco de esta versión

Anticipar, con 2 horas de margen, que un rodillo que hoy está bajo 40 °C alcance esa temperatura.

El umbral de 40 °C es un supuesto basado en los datos, no validado con criterios de mantenimiento o del fabricante.

## Datos

- Telemetría de 55 de 60 rodillos, del 12 de enero al 17 de febrero de 2026 (55.638 registros; 45.171 filas utilizables para el objetivo de 2 h, con 5,0% de eventos).
- Variables: temperaturas, aceleración radial y axial, audio, rpm, voltaje y alertas del sistema.
- Hay vacíos entre el 24 y 29 de enero y entre el 6 y 11 de febrero.
- **Grupo A** (rodillos 1 a 30) tiene datos desde el 12 de enero; **grupo B** (31 a 60), desde el 30 de enero.

![Cadencia diaria de registros por grupo](images/cadencia_registros.png)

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

Se comparan regresión logística (referencia, básica y con segmento), boosting de scikit-learn, Random Forest, XGBoost y LightGBM.

Separación temporal actual: entrenamiento del 12 de enero al 1 de febrero (25.000 filas; 3.464 del grupo B), validación del 2 al 5 de febrero (5.635 filas) y prueba del 12 al 17 de febrero (14.260 filas).

| Modelo | PR-AUC validación | PR-AUC prueba | Precisión | Recall | % anticipados | Mediana aviso |
|---|---|---|---|---|---|---|
| 1. Referencia | 0,622 | 0,81 | 52% | 0,87 | 87,65% | 96,0 min |
| 2. Logística | 0,607 | 0,82 | 52% | 0,88 | 88,27% | 97,3 min |
| 3. Logística + segmento | 0,631 | 0,84 | 70% | 0,80 | 82,10% | 92,2 min |
| 4. Boosting + segmento | 0,615 | 0,82 | 81% | 0,62 | 76,54% | 78,5 min |
| 5. Random Forest + segmento (elegido) | 0,671 | 0,82 | 79% | 0,66 | 75,31% | 80,3 min |
| 6. XGBoost + segmento | 0,658 | 0,80 | 78% | 0,72 | 80,86% | 86,0 min |
| 7. LightGBM + segmento | 0,611 | 0,81 | 80% | 0,63 | 76,54% | 78,1 min |

La precisión, el recall y los episodios (162 en prueba) se miden con un punto de corte fijado en validación para cada modelo.

Con el modelo elegido, el PR-AUC en prueba es **0,83 en ambos grupos**, pero con comportamientos distintos bajo el mismo corte: **Grupo A** logra mayor precisión (0,84) y menor recall (0,58), mientras **Grupo B** muestra precisión de 0,74 y recall de 0,77. Los rodillos con mayor riesgo promedio en prueba son `53`, `3`, `59`, `50` y `55`.

Random Forest gana en validación, pero **la ventaja no se mantiene claramente en prueba** (donde `3. Logística + segmento` llega a 0,84). Ese es el principal punto a mejorar.

### Sensibilidad al horizonte de anticipación

Evaluado en validación (12-ene al 01-feb train / 02 al 05-feb val), reconstruyendo `y` para 1, 2, 4 y 6 horas. El PR-AUC sube con el horizonte (de 0,54 a 0,88 para el modelo elegido) junto con la tasa base (`azar`, de 1% a 13%), mientras que la mejora relativa sobre el azar cae.

![PR-AUC en validación por horizonte](images/pr_auc_horizontes.png)

## Limitaciones

- Periodo corto, con vacíos, y validación de solo 4 días usada para elegir modelo y punto de corte.
- El periodo de prueba es más caluroso que los anteriores.
- El grupo B tiene pocos días de entrenamiento.
- El umbral de 40 °C no está validado (supuesto del modelo).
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
6. **Presentación y orden del repositorio:** agregar un resumen visual de los resultados, funciones compartidas entre notebooks y documentación de los datos.

## Cómo reproducirlo

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn xgboost lightgbm jupyter
```

Se necesita la base SQLite en `data/rollers.sqlite3`, con las tablas `units`, `device_messages` y `roller_states`. Los notebooks se ejecutan en orden: 01, 02 y 03.