

# Documentación de la sección de limpieza y preparación de datos
---

## 1. Descarga y carga del conjunto de datos

**Objetivo:**  
Obtener y cargar el dataset `fake_news_spanish.csv` que contiene las noticias extraídas de diversas fuentes.

**Pasos realizados:**  
- Se cargó el archivo CSV utilizando `pandas.read_csv()`, ajustando parámetros como el separador y la codificación para asegurar la correcta lectura de los datos.
- Se imprimieron las dimensiones y se visualizaron las primeras filas para confirmar la estructura del dataset.
- Se utilizó `df.info()` para obtener información sobre los tipos de datos y la cantidad de valores no nulos en cada columna.
  
**Casos abordados:**  
- Posibles problemas con el delimitador o codificación fueron resueltos mediante el ajuste de los parámetros en `read_csv`.
- Se verificó que las columnas clave (por ejemplo, `Titulo`, `Descripcion`, `Fecha`, etc.) se cargaran correctamente.

---

## 2. Exploración inicial y análisis de calidad de datos

**Objetivo:**  
Conocer la estructura, calidad y posibles inconsistencias del dataset.

**Pasos realizados:**  
- Se imprimieron las dimensiones del dataset y se mostraron las primeras filas para tener una visión general de los datos.
- Se ejecutó `df.info()` para revisar los tipos de datos y se usó `df.isnull().sum()` para identificar valores faltantes.
- Se realizaron estadísticas descriptivas (con `df.describe()`) para entender la distribución de las variables numéricas y la dispersión de los datos.

**Casos abordados:**  
- Se identificaron valores nulos en algunas columnas, lo que indicaba la necesidad de aplicar un tratamiento en pasos posteriores.
- Se evaluó la existencia de inconsistencias en los datos que podrían afectar el procesamiento posterior.

---

## 3. Limpieza de duplicados y manejo de valores faltantes

**Objetivo:**  
Eliminar registros duplicados y tratar los valores faltantes para evitar sesgos y errores en el análisis.

**Pasos realizados:**  
- **Eliminación de Duplicados:**  
  Se eliminó la duplicación de registros usando `df.drop_duplicates()`, lo que redujo el número de muestras y evitó redundancias.
  
- **Manejo de valores faltantes:**  
  Las columnas de texto (por ejemplo, `Titulo` y `Descripcion`) se rellenaron con cadenas vacías mediante `fillna('')`, asegurando que ningún registro contenga valores nulos que puedan afectar el procesamiento de textos.

**Casos abordados:**  
- Se detectaron registros duplicados que podían distorsionar el análisis y el entrenamiento del modelo.
- La presencia de valores nulos en columnas clave se solucionó para garantizar la integridad del dataset.

---

## 4. Limpieza y normalización de textos

**Objetivo:**  
Transformar los textos en un formato estandarizado y homogéneo, reduciendo la variabilidad morfológica y eliminando ruido.

**Pasos Realizados:**  

### 4.1. Limpieza básica
- **Conversión a minúsculas:**  
  Se convirtieron todos los textos a minúsculas para evitar distinciones por mayúsculas/minúsculas.
  
- **Eliminación de URLs:**  
  Se utilizaron expresiones regulares para eliminar cualquier fragmento que corresponda a URLs, ya que no aportan información semántica relevante.
  
- **Eliminación de Caracteres No Alfabéticos:**  
  Se removieron dígitos, puntuación y caracteres especiales, manteniendo únicamente letras (incluyendo acentos y la letra ñ) y espacios.
  
- **Eliminación de Espacios Extra:**  
  Se limpiaron los textos eliminando espacios redundantes, lo que ayuda a obtener una tokenización más precisa.

### 4.2. Tokenización, eliminación de stopwords y stemming
- **Tokenización:**  
  Se dividió el texto en palabras utilizando el método `split()`.
  
- **Eliminación de stopwords:**  
  Se removieron las palabras de poca relevancia (por ejemplo, artículos, preposiciones, conjunciones) utilizando la lista de stopwords de NLTK para español.
  
- **Stemming:**  
  Se aplicó el algoritmo **SnowballStemmer** para español, que reduce cada palabra a su raíz. De esta forma, variantes morfológicas (como “corriendo”, “corrí” y “correr”) se agrupan bajo una misma forma base, reduciendo la dimensionalidad y mejorando la calidad del análisis textual.

**Casos abordados:**  
- **Ruido en el Texto:**  
  Se eliminaron elementos innecesarios como URLs, dígitos y puntuación que podían interferir en el análisis semántico.
  
- **Variabilidad morfológica:**  
  La aplicación del stemming ayuda a agrupar diferentes formas de una palabra, lo cual es crucial para modelos de análisis de textos que buscan patrones comunes en el vocabulario.
  
- **Espacios y formato:**  
  Se aseguraron textos sin espacios redundantes y en un formato homogéneo, facilitando la vectorización posterior.

---

## 5. Ingeniería de características adicionales

**Objetivo:**  
Generar variables adicionales que aporten información útil para el modelado y la evaluación del desempeño del modelo.

**Pasos realizados:**  
- **Longitud del Contenido:**  
  Se calculó el número de palabras en la columna `Descripcion` y se almacenó en una nueva columna `content_length`. Esto permite analizar la extensión de cada noticia y detectar posibles valores atípicos.
  
- **Conversión de fechas:**  
  Se verificó y se convirtió la columna `Fecha` a un formato de fecha utilizando `pd.to_datetime()`, lo que facilita análisis temporales y tendencias a lo largo del tiempo.

**Casos abordados:**  
- Se identificaron posibles outliers en la longitud del contenido que podrían afectar el análisis.
- La transformación de la columna de fechas permite análisis cronológicos, lo cual es útil en el contexto de noticias.

---

## 6. Visualización y evidencias de transformación

**Objetivo:**  
Generar gráficos y tablas que evidencien la efectividad de las transformaciones y que permitan identificar posibles mejoras.

**Pasos Realizados:**  
- **Histograma de la longitud del contenido:**  
  Se generó un histograma (junto con una curva de densidad) para visualizar la distribución del número de palabras en la columna `Descripcion`. Esto ayuda a identificar la variabilidad y la presencia de valores atípicos.
  
- **Boxplot:**  
  Se utilizó un boxplot para detectar posibles valores extremos en la longitud del contenido.
  
- **Estadísticas descriptivas:**  
  Se calcularon medidas como la media, mediana y desviación estándar para validar que la distribución de las variables sea coherente.

**Casos abordados:**  
- Se verificó que las transformaciones realizadas redujeran la variabilidad innecesaria y que el dataset resultante fuera consistente.
- Se identificaron y justificaron valores atípicos, lo que permite realizar ajustes adicionales si fuera necesario.

---

## 7. Conjunto de datos preprocesado

**Objetivo:**  
Guardar el dataset final, que ha sido limpiado y transformado, para su uso en etapas posteriores del proyecto (modelado y evaluación).

**Pasos realizados:**  
- Se exportó el dataset preprocesado a un archivo CSV 'fake_news_spanish_preparado.csv' utilizando `df.to_csv()`.
- Se documentó el proceso de transformación, justificando que el conjunto de datos final es óptimo para entrenar modelos de detección de noticias falsas debido a su homogeneidad y limpieza.

---

## Resumen

Cada paso de la limpieza y preparación de datos se ha implementado para asegurar que el conjunto de datos sea lo más limpio y libre de ruido posible. La transformación del texto mediante limpieza, tokenización, eliminación de stopwords y stemming ha reducido la variabilidad morfológica y ha permitido obtener una representación más compacta y significativa del contenido textual. Además, la ingeniería de características (por ejemplo, la longitud del contenido) y la conversión han limpiado el dataset, facilitando tanto el análisis exploratorio como el entrenamiento de los modelos implementados despues.

