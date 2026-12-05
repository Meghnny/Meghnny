# Ficha del modelo · Alerta Temprana PM2.5 Valle de Aburrá

| | |
|---|---|
| **Qué predice** | Si el promedio diario de PM2.5 de mañana superará la norma colombiana de 37 µg/m³ y la hora pico esperada |
| **Tipo de modelo** | Regresión Logística (`class_weight="balanced"`) comparada contra Árbol de Decisión (`max_depth=4`) |
| **Datos de entrenamiento** | `aire_pm25_diario.csv` + `aire_pm25_horario.csv` (SIATA), registros anteriores al 1 de abril de 2024 |
| **Datos de prueba** | Registros del 1 de abril al 31 de julio de 2024 (corte cronológico) |
| **Métrica** | Regresión Logística: Recall = `0.981` (98,1 %), Precisión = `0.346`, F1 = `0.512`, AUC-ROC = `0.986` · Predicción de hora pico: MAE = `3.64` horas |
| **Comparado con** | Árbol de Decisión (`max_depth=4`): Recall = `1.000` (100 %), Precisión = `0.318`, F1 = `0.482`, AUC-ROC = `0.984` |

## Resultados comparativos (conjunto de prueba: abril – julio 2024)

| Modelo | Recall (Sensibilidad) | Precisión | F1-Score | AUC-ROC |
|:---|---:|---:|---:|---:|
| **Regresión Logística** | 0.981 | 0.346 | 0.512 | 0.986 |
| **Árbol de Decisión (`max_depth=4`)** | 1.000 | 0.318 | 0.482 | 0.984 |

## Para qué sirve
Anticipar con 24 horas episodios críticos de PM2.5 para emitir alertas preventivas en colegios, hospitales y actividades deportivas al aire libre.

## Para qué NO debe usarse
No reemplaza los pronósticos meteorológicos oficiales del SIATA ni sirve para diagnósticos clínicos individuales o sanciones legales.

## Limitaciones conocidas
- Al priorizar un *Recall* alto (98,1 % – 100 %) para no dejar pasar días peligrosos para la salud, la precisión baja (~32 % – 35 %), generando falsas alarmas preventivas.
- La hora pico diaria presenta mayor variabilidad (MAE de `3.64` horas) porque depende de dinámicas meteorológicas horarias (lluvia, viento, radiación solar) no incluidas en los CSV.
- Desbalance de clases: solo 180 días-estación superaron los 37 µg/m³ en el periodo analizado.

## Cómo usamos la IA
La IA ayudó a cruzar las series horarias y diarias y a estructurar el código de clasificación; el equipo verificó manualmente los 180 días-estación sobre la norma y validó el corte temporal de prueba.
