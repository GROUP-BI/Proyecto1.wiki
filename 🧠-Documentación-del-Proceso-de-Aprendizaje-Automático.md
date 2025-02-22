Esta sección presenta la documentación del proceso de aprendizaje automático realizado para detectar noticias falsas en el ámbito político. La estructura se basa en el Machine Learning Canvas adaptado de CRISP-ML(Q), asegurando que cada componente del proceso esté alineado con los objetivos del negocio.

---

## 1. Entendimiento del Negocio y Enfoque Analítico

### 1.1. Oportunidad del Negocio  
El proyecto aborda la necesidad de identificar noticias falsas en el ámbito político, dado su impacto negativo en la opinión pública, la gobernabilidad y las relaciones internacionales. La solución propuesta permitirá a las organizaciones detectar de manera eficiente este tipo de noticias, facilitando la toma de decisiones informadas y la implementación de estrategias de mitigación.

### 1.2. Objetivos  
- **Objetivo General:** Desarrollar modelos de analítica de textos que permitan identificar noticias falsas en el ámbito político.  
- **Objetivos Específicos:**  
  - Construir y evaluar al menos tres modelos de aprendizaje automático para realizar la clasificación de noticias.  
  - Identificar las palabras clave más relevantes en las noticias falsas.  
  - Proporcionar un archivo de predicciones en formato CSV para evaluar el desempeño del modelo seleccionado mediante el cálculo del F1-score.  

### 1.3. Criterios de Éxito  
- Obtener un F1-score elevado en la detección de noticias falsas.  
- Lograr que el modelo seleccionado sea capaz de identificar patrones lingüísticos característicos de este tipo de noticias.  
- Presentar los resultados de manera clara y comprensible para los usuarios finales.  

### 1.4. Beneficiarios  
El principal beneficiario de esta solución es cualquier organización o entidad gubernamental interesada en detectar y mitigar la difusión de noticias falsas en el ámbito político. La herramienta desarrollada permitirá identificar patrones de desinformación y tomar acciones para contrarrestar sus efectos.

### 1.4. Canvas

[Click acá para verlo 😀](https://github.com/user-attachments/files/18926249/Informe_Proyecto_FAKE_NEWS.pdf)

---

## 2. Impacto y Enfoque Analítico

### 2.1. Impacto de la Solución  
La implementación de esta solución contribuirá a reducir la propagación de noticias falsas, promoviendo un entorno informativo más transparente y confiable. Además, permitirá a las organizaciones anticipar posibles riesgos reputacionales y responder de manera proactiva a la desinformación.

### 2.2. Categoría del Análisis  
- **Categoría:** Análisis predictivo.  
- **Tipo de Aprendizaje:** Supervisado, dado que el conjunto de datos utilizado incluye etiquetas que indican si una noticia es verdadera o falsa.  
- **Tarea de Aprendizaje:** Clasificación binaria, cuyo objetivo es predecir si una noticia pertenece a la categoría de noticias falsas o verdaderas.

---

## 3. Decisiones Procesables para el Usuario Final

Los resultados generados por el modelo analítico permitirán al usuario final tomar decisiones fundamentadas, tales como:  
- Identificar y bloquear la difusión de noticias falsas en plataformas digitales.  
- Implementar campañas de concienciación para reducir el impacto de la desinformación.  
- Fortalecer los procesos de verificación de hechos dentro de las organizaciones.

---

## 4. Criterios de Éxito

### 4.1. Criterios de Éxito para el Despliegue del Modelo  
- Lograr un F1-score mínimo del 0.80 en el conjunto de prueba.  
- Mantener una tasa de falsos positivos y falsos negativos por debajo del 20%.  
- Garantizar que el modelo seleccionado sea eficiente y escalable para procesar grandes volúmenes de datos.  

### 4.2. Restricciones de Equidad  
Se busca garantizar que el modelo no presente sesgos hacia ciertos tipos de noticias o fuentes de información, promoviendo un análisis objetivo y equitativo.

---

## 5. Uso del Modelo y Frecuencia de Aplicación

- **Modo de Uso:** El modelo será utilizado en modo batch, procesando lotes de noticias de manera periódica.  
- **Frecuencia de Uso:** Se recomienda realizar el análisis de noticias diariamente, permitiendo detectar de manera oportuna cualquier intento de desinformación.  

---

