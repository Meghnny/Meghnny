# 🦈 DataC · Data Tank Medellín

**Encargo:** Aire  
**Equipo:** @DanielaA16 · @nicolasparrare-beep (Capitán del repo) · @Meghnny (Domador de la IA) · @crepo20 (Analista) · @Sazavi-84 · @SantiagoDG12093 (Anfitrión)  
**Taller:** Data Tank · EstudIA · Universidad EAFIT · 5 de diciembre de 2026

## ❓ La pregunta
¿Podemos anticipar con 24 horas si el promedio diario de PM2.5 en el Valle de Aburrá superará la norma colombiana de 37 µg/m³ y cuál será su hora pico a partir de los datos de hoy?

## 💡 El hallazgo
Entre julio de 2023 y julio de 2024 hubo **180 días-estación** sobre la norma (37 µg/m³); nuestra **Regresión Logística** detecta el **98,1 %** (`Recall = 0.981`, `AUC-ROC = 0.986`) de los días críticos con 24 horas de anticipación.

![Comparación de modelos](modelo/comparacion_arbol_aire.png)

## 🤖 El modelo
- **Ruta:** 🌳 Árbol (Python / Google Colab + Gradio)
- **Qué predice:** Si el promedio diario de PM2.5 de mañana superará el umbral crítico de 37 µg/m³ (clasificación binaria) y la hora pico estimada del día siguiente.
- **Con qué pistas:** PM2.5 promedio diario de hoy (`pm25_ayer`), promedio de la franja crítica de la mañana 8:00–10:00 a. m. (`pico_manana_ayer`), indicador de fin de semana (`fin_de_semana`) y mes del año (`mes`), cruzando los datos diarios y horarios del SIATA.
- **Qué tan bien funciona:**
  - **Regresión Logística (`class_weight="balanced"`):** `Recall = 0.981` (98,1 %), `Precisión = 0.346`, `F1-Score = 0.512`, `AUC-ROC = 0.986`.
  - **Árbol de Decisión (`max_depth=4`):** `Recall = 1.000` (100 %), `Precisión = 0.318`, `F1-Score = 0.482`, `AUC-ROC = 0.984`.
  - **Predicción de hora pico:** error absoluto medio (`MAE`) de `3.64` horas.
- **Archivos:**
  - Cuaderno de entrenamiento y app: [`modelo/arbol_aire.ipynb`](modelo/arbol_aire.ipynb)
  - Ficha técnica del modelo: [`modelo/MODEL_CARD.md`](modelo/MODEL_CARD.md)
  - Mini-app interactiva (Gradio): *(pega aquí tu enlace `https://f5c519315c72fb1720.gradio.live`)*

## ✅ IA y verificación
- **Lo que hizo la IA:** Apoyó en el cruce entre las tablas horarias (`aire_pm25_horario.csv`) y diarias (`aire_pm25_diario.csv`), la ingeniería de variables rezagadas, la comparación de clasificadores y el despliegue de la interfaz en Gradio.
- **Lo que verificamos nosotros:** Comprobamos directamente sobre `aire_pm25_diario.csv` el conteo exacto de **180 días-estación** que superaron la norma (`supera_norma_37 == "SI"`), auditamos que la división entrenamiento/prueba respetara el orden cronológico (antes vs. después del 1 de abril de 2024) y validamos que la métrica prioritaria fuera el *Recall* por el costo sanitario de omitir alertas.

## 📣 Nuestra recomendación
Implementar un sistema de **alerta preventiva con 24 horas de antelación** dirigido a colegios, hospitales y escenarios deportivos del Valle de Aburrá cuando la probabilidad de superar los 37 µg/m³ supere el 50 %, priorizando la sensibilidad del modelo (*Recall* > 98 %) para restringir actividad física intensa en la franja crítica matutina (8:00 a 10:00 a. m.), especialmente en meses de transición climática como marzo.

## 🧠 Lo que aprendimos
Aprendimos que en problemas de salud pública ambiental no basta con medir la exactitud global: ajustar el balanceo de clases y optimizar el *Recall* permite detectar casi la totalidad de los episodios críticos, y cruzar datos horarios con diarios aporta señales clave sobre la acumulación matutina de contaminantes.

---
**Datos:** ver [`datos/README.md`](datos/README.md) para la descripción completa de las fuentes del SIATA.
