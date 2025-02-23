Esta sección presenta el proceso de construcción, ajuste y evaluación de los modelos de aprendizaje automático desarrollados para detectar noticias falsas en el ámbito político. Se implementaron cinco algoritmos distintos con el objetivo de abarcar un panorama más amplio al igual que poder observar con mayor profundidad sus diferencias. El objetivo principal fue seleccionar el modelo con el mejor desempeño, considerando tanto la precisión en la clasificación como la capacidad de generalización.

---

## 1. Construcción de Modelos

### 1.1. Algoritmos Seleccionados  
Los modelos fueron seleccionados considerando su capacidad para procesar datos textuales y su eficacia en tareas de clasificación binaria. Los algoritmos implementados fueron los siguientes:  

- **Modelo 1:** **Regresion Logistica Juan Jose Cediel**
  - Justificación: El modelo de regresión logística se seleccionó porque es especialmente eficaz para problemas de clasificación binaria, como la detección de noticias falsas, y se adapta muy bien a datos de alta dimensionalidad y dispersos, típicos tras la vectorización de textos. Su interpretabilidad permite comprender la influencia de cada variable en la predicción, facilitando la toma de decisiones y la identificación de posibles mejoras en el modelo. Además, es un método eficiente desde el punto de vista computacional, lo que resulta ventajoso en escenarios con grandes volúmenes de datos, y los resultados obtenidos (altas métricas en precisión, recall y AUC) confirmaron su idoneidad para distinguir entre noticias reales y falsas.

- **Modelo 2: K-Nearest Neighbors (KNN)**   Franklin fernandez y Mateo Chilito
  - Justificación: Este modelo es altamente relevante para la detección de noticias falsas debido a su capacidad para identificar similitudes textuales mediante el análisis de la proximidad entre vectores de características. Al evaluar una noticia en función de sus vecinos más cercanos dentro del espacio vectorial, KNN permite clasificarla como verdadera o falsa basándose en patrones lingüísticos previamente identificados. Este enfoque resulta especialmente útil para detectar estructuras textuales y terminología comunes en contenidos de desinformación. Además, su simplicidad y eficiencia lo convierten en una opción adecuada ya que la interpretabilidad y la rapidez en la clasificación son fundamentales, garantizando resultados precisos incluso con conjuntos de datos de tamaño moderado.

- **Modelo 3: Decision Tree**    Franklin fernandez y Mateo Chilito
  - Justificación: Es relevante debido a su capacidad para ofrecer decisiones claras y comprensibles basadas en características específicas del texto, como la presencia de determinadas palabras clave o la longitud del contenido. Su estructura jerárquica permite visualizar el proceso de clasificación, lo que facilita la interpretación de los resultados y fortalece la confianza del usuario final. Además, este modelo es eficiente y rápido, lo que lo convierte en una opción óptima para procesar grandes volúmenes de noticias en tiempo real. La posibilidad de identificar las variables más influyentes en la clasificación también contribuye a mejorar la transparencia y explicabilidad de los resultados, aspectos importantes en el contexto de la detección de desinformación.

- **Modelo 4: Random Forest**    Franklin fernandez y Mateo Chilito
  - Justificación: El modelo ha sido seleccionado debido a su capacidad para ofrecer una mayor precisión y robustez en la clasificación de noticias falsas mediante la combinación de múltiples árboles de decisión. Al generar un conjunto de árboles que votan para determinar la clase final, este modelo reduce significativamente el riesgo de sobreajuste, mejorando así su capacidad de generalización a nuevos datos. Su eficacia para manejar conjuntos de datos de gran tamaño y su capacidad para capturar relaciones complejas entre las características del texto lo convierten en una opción ideal para garantizar resultados fiables y consistentes. Además, la capacidad de este modelo para identificar las características más relevantes del texto permite comprender mejor los patrones lingüísticos asociados a la desinformación, facilitando así su detección y mitigación.

- **Modelo 5: Naive Bayes**    Franklin fernandez y Mateo Chilito
  - Justificación: El modelo es particularmente adecuado para este proyecto debido a su eficiencia y rapidez en la clasificación de texto basada en probabilidades. Este modelo calcula la probabilidad de que una noticia pertenezca a una categoría específica considerando la frecuencia y distribución de las palabras presentes en el texto. Su simplicidad y bajo costo computacional lo convierten en una opción ideal para procesar grandes volúmenes de datos en tiempo real, lo que resulta crucial para detectar y detener la propagación de noticias falsas en plataformas digitales. Además, su capacidad para manejar datos de texto con alta dimensionalidad garantiza un rendimiento eficiente y preciso, incluso en escenarios donde el vocabulario es amplio y diverso.


Cada modelo fue entrenado utilizando el conjunto de datos preprocesado y dividido en conjuntos de entrenamiento y prueba, garantizando una evaluación objetiva de su desempeño.

---

## 2. Ajuste y Entrenamiento de los Modelos

Durante el proceso de entrenamiento, se realizaron ajustes en los hiperparámetros de cada algoritmo para optimizar su rendimiento. Este proceso incluyó la selección de parámetros específicos según las características de cada modelo.  

Se aplicaron técnicas de validación cruzada para evaluar la capacidad de generalización de los modelos y prevenir el sobreajuste. La validación se realizó utilizando una división en **k-folds**, lo que permitió obtener métricas más confiables y representativas del rendimiento real de los modelos.

---

## 3. Evaluación de Desempeño

La evaluación del desempeño de los modelos se realizó utilizando métricas estándar para tareas de clasificación binaria, incluyendo:  
- **Precisión (Accuracy):** Porcentaje de predicciones correctas sobre el total de ejemplos evaluados.  
- **Recall (Sensibilidad):** Proporción de ejemplos positivos correctamente identificados.  
- **F1-Score:** Promedio armónico entre la precisión y el recall, utilizado como métrica principal para seleccionar el mejor modelo.  

Los resultados obtenidos para cada modelo fueron los siguientes:  

- **Modelo 0: Regression Logistica**  
  - **Accuracy:** 0.8945  
  - **Precision:** 0.8982 
  - **Recall:** 0.8945
  - **F1-Score:** 0.8931 
  - **ROC_AUC:** 0.9528


- **Modelo 1: K-Nearest Neighbors (KNN)**  
  - **Accuracy:** 0.7473  
  - **Precision:** 0.76  
  - **Recall:** 0.83  
  - **F1-Score:** 0.7921  
  - **ROC_AUC:** 0.7873  

- **Modelo 2: Decision Tree**  
  - **Accuracy:** 0.8398  
  - **Precision:** 0.79  
  - **Recall:** 0.99  
  - **F1-Score:** 0.8775  
  - **ROC_AUC:** 0.8364  

- **Modelo 3: Random Forest**  
  - **Accuracy:** 0.9162  
  - **Precision:** 0.90  
  - **Recall:** 0.96  
  - **F1-Score:** 0.9299  
  - **ROC_AUC:** 0.9611  

- **Modelo 4: Naive Bayes**  
  - **Accuracy:** 0.8476  
  - **Precision:** 0.81  
  - **Recall:** 0.97  
  - **F1-Score:** 0.8804  
  - **ROC_AUC:** 0.9154  

---

## 4. Selección del Mejor Modelo

Tras comparar los resultados de los cinco modelos evaluados, se seleccionó Random Forest como el modelo más adecuado para este proyecto. Este modelo obtuvo el mayor valor de F1-Score de 0.9299, demostrando un equilibrio óptimo entre precisión y sensibilidad. La capacidad de Random Forest para capturar patrones complejos mediante la combinación de múltiples árboles de decisión, así como su robustez frente al sobreajuste, lo convierten en la opción ideal para la detección de noticias falsas. Además, su alto valor de ROC_AUC: 0.9611 evidencia una excelente capacidad de discriminación, asegurando un rendimiento fiable tanto para detectar noticias falsas como para evitar falsos positivos. En conjunto, se selecciona debido a su rendimiento sobresaliente en términos de precisión, recall, así como por su capacidad para manejar grandes volúmenes de datos textuales de manera eficiente y precisa, alineándose así con los objetivos del proyecto de garantizar la detección temprana y precisa de desinformación.

---
