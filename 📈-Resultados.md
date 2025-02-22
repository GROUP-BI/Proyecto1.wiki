Esta sección presenta los principales resultados obtenidos tras la implementación y evaluación de los modelos de aprendizaje automático. Se analiza el desempeño del modelo seleccionado y se identifican las palabras clave que permiten detectar noticias falsas, proporcionando información relevante para que la organización pueda tomar decisiones fundamentadas.

---

## 1. Descripción de los Resultados

Se describen los resultados obtenidos para cada modelo desarrollado, destacando las métricas de calidad y su impacto en el cumplimiento de los objetivos del negocio. El análisis incluye una comparación de los modelos evaluados y la justificación de la selección del modelo final, considerando su capacidad para identificar patrones característicos en las noticias falsas.  

## **1. Descripción de los Resultados**  

Se describen los resultados obtenidos para cada modelo desarrollado, destacando las métricas de calidad y su impacto en el cumplimiento de los objetivos del negocio. El análisis incluye una comparación de los modelos evaluados y la justificación de la selección del modelo final, considerando su capacidad para identificar patrones característicos en las noticias falsas.  

- **K-Nearest Neighbors (KNN):**  
  - Logró un F1-Score de **0.7921**, mostrando una capacidad moderada para identificar noticias falsas.  
  - Su **Recall (0.83)** indica que puede detectar la mayoría de las noticias falsas, aunque su precisión es menor, lo que genera más falsos positivos.  
  - Este modelo es útil para identificar similitudes textuales, aunque su desempeño fue inferior al de otros modelos más avanzados.  

- **Decision Tree:**  
  - Alcanzó un F1-Score de **0.8775**, demostrando una buena capacidad para distinguir entre noticias verdaderas y falsas.  
  - Con un **Recall de 0.99**, este modelo sobresale por su capacidad para identificar correctamente las noticias falsas, minimizando los falsos negativos.  
  - La interpretabilidad de su estructura jerárquica permite comprender qué características son más relevantes para la detección de desinformación.  

- **Random Forest:**  
  - Este modelo obtuvo el mejor rendimiento, con un **F1-Score de 0.9299** y un **ROC_AUC de 0.9611**, evidenciando su capacidad para capturar patrones complejos y manejar grandes volúmenes de texto de manera eficiente.  
  - La combinación de múltiples árboles de decisión mejora la precisión y reduce el riesgo de sobreajuste, lo que garantiza un rendimiento consistente en diferentes conjuntos de datos.  

- **Naive Bayes:**  
  - Con un F1-Score de **0.8804** y un Recall de **0.97**, este modelo demostró ser rápido y eficiente para la clasificación de texto, especialmente al detectar noticias falsas.  
  - Aunque su precisión fue menor en comparación con Random Forest, su bajo costo computacional lo convierte en una opción adecuada para implementaciones en tiempo real.  

- **Regresión Logística: **   
  - Su alto **Recall (0.96)** demuestra su capacidad para identificar correctamente la mayoría de las noticias falsas, reduciendo los falsos negativos.  
  - Además, su **ROC_AUC (0.92)** evidencia una buena capacidad de discriminación para diferenciar entre noticias verdaderas y falsas.  
  - Su eficiencia computacional y simplicidad lo convierten en una opción robusta, especialmente para conjuntos de datos grandes y dispersos.  

---

## 2. Análisis de Palabras Clave y Estrategia

### 2.1. Palabras Clave Identificadas  
Se realizó un análisis de las palabras más frecuentes en las noticias clasificadas como falsas, identificando términos y expresiones que presentan una alta correlación con este tipo de contenido. Este análisis permite comprender los patrones lingüísticos utilizados en las noticias falsas, facilitando su detección y diferenciación de las noticias verídicas.  

*(por completar cuando terminemos)*

### 2.2. Estrategias para la Organización  
Con base en las palabras clave identificadas, se proponen estrategias que la organización puede implementar para mitigar la difusión de noticias falsas. Estas estrategias incluyen la detección temprana de contenido sospechoso, la verificación automatizada de textos y la generación de alertas para los responsables de monitorear la información publicada en medios digitales.  

*(por completar cuando terminemos)*

---

## 3. Archivo de Predicciones en Formato CSV

Como parte de los entregables del proyecto, se generó un archivo en formato CSV denominado `particion_prueba_estudiantes.csv`, el cual contiene una columna adicional con las etiquetas asignadas por el modelo seleccionado. Este archivo permitirá calcular el F1-score del modelo y compararlo con los resultados obtenidos por otros equipos participantes.  

*(por completar cuando terminemos)*


---
