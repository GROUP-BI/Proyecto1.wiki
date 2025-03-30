# Sección 1. Proceso de Automatización y API

## Automatización del Proceso

En esta etapa, el rol de ingeniero de datos se encargó de construir un flujo automatizado que permite:

- Preparar los datos para entrenamiento.
- Entrenar el modelo analítico basado en aprendizaje automático.
- Guardar el modelo entrenado en un archivo `.joblib` para su posterior reutilización.
- Cargar el modelo al iniciar la aplicación, manteniéndolo en memoria.
- Exponer una API REST que permite realizar predicciones y reentrenar el modelo.

Este flujo se encuentra implementado principalmente en el archivo:

- `backend/pipeline/pipeline.py`: contiene la lógica para construir, entrenar, guardar y cargar el pipeline del modelo.

## Descripción de los Endpoints

La API fue desarrollada usando **FastAPI** y está definida en los siguientes archivos:

- `backend/api/endpoints/prediction.py`
- `backend/api/endpoints/retraining.py`

### 1. Endpoint de Predicción

**Ruta:** `POST /api/v1/predict`

**Descripción:** Recibe una o más instancias de texto con sus identificadores y devuelve, para cada una:

- La predicción (`FAKE` o `REAL`)
- La probabilidad asociada

**Ejemplo de entrada:**

```json
{
  "news_items": [
    {
      "id": 1,
      "text": "Una noticia sospechosa sobre vacunas y chips..."
    }
  ]
}
```

**Ejemplo de respuesta:**

```json
{
  "predictions": [
    {
      "id": 1,
      "prediction": "FAKE",
      "probability": 0.87
    }
  ],
  "model_version": "1.0.0"
}
```

### 2. Endpoint de Reentrenamiento

**Ruta:** `POST /api/v1/retrain`

**Descripción:** Recibe un conjunto de textos etiquetados con la clase real (`FAKE` o `REAL`) para realizar un reentrenamiento completo del modelo. Este proceso ocurre en segundo plano y actualiza el archivo del modelo.

**Ejemplo de entrada:**

```json
{
  "new_data": [
    {
      "text": "Texto nuevo para reentrenar el modelo",
      "label": "FAKE"
    }
  ]
}
```

**Ejemplo de respuesta (202 Accepted):**

```json
{
  "message": "Proceso de reentrenamiento iniciado en segundo plano. El nuevo modelo estará disponible en breve.",
  "precision": 0.0,
  "recall": 0.0,
  "f1_score": 0.0,
  "new_model_version": "pending update..."
}
```

> Las métricas se devuelven como `placeholder`, ya que el entrenamiento es asincrónico.

## Definiciones de Reentrenamiento

A continuación, se proponen tres estrategias de reentrenamiento posibles:

### 1. Reentrenamiento completo con nuevos datos

- **Descripción:** Se entrena un nuevo modelo solo con los nuevos datos proporcionados.
- **Ventaja:** Refleja rápidamente los patrones recientes.
- **Desventaja:** Puede olvidar información útil de datos históricos.

### 2. Reentrenamiento completo con datos combinados

- **Descripción:** Se mezclan los nuevos datos con una muestra representativa de datos antiguos y se reentrena todo desde cero.
- **Ventaja:** Conserva conocimiento previo.
- **Desventaja:** Requiere acceso y almacenamiento de datos anteriores.

### 3. Aprendizaje incremental (`partial_fit`)

- **Descripción:** Solo se actualiza el modelo con los nuevos datos, sin reentrenar completamente.
- **Ventaja:** Más eficiente en tiempo y recursos.
- **Desventaja:** No todos los algoritmos lo soportan.

### Estrategia implementada

Para este proyecto se implementó la **Estrategia 1**: reentrenamiento completo con nuevos datos, por su simplicidad y porque cumple con el propósito de demostrar el flujo completo de actualización del modelo en producción.

## Formato de Datos

- Los datos de entrada y salida de los endpoints siguen el formato JSON.
- El esquema de los datos es consistente con el archivo CSV original, considerando campos como `text`, `label` e `id`.
- La preparación de datos es manejada automáticamente por el pipeline interno.

## Repositorio del modelo

- El modelo entrenado se guarda en: `backend/models/pipeline_model.joblib`
- Es cargado automáticamente al iniciar la API.
