## Desarrollo de la aplicación y justificación

### Usuario objetivo y proceso de negocio

La aplicación desarrollada está diseñada para asistir a este rol en dos tareas clave:

- Evaluar rápidamente la veracidad de una noticia, proporcionando una predicción basada en un modelo de aprendizaje automático entrenado con datos reales.
- Reentrenar el modelo con nuevas noticias etiquetadas, lo que permite mejorar continuamente la precisión del sistema y adaptarse a nuevas estrategias de desinformación.

Esto aporta valor al proceso de **detección temprana de fake news**, una actividad crítica para preservar la integridad de la información pública, especialmente en contextos políticos o sanitarios.

---

### Aplicación web desarrollada

Se desarrolló una **aplicación web funcional y moderna** utilizando tecnologías actuales como:

- **Frontend:** Vite + React + TypeScript + TailwindCSS.
- **Backend:** FastAPI + Scikit-learn + Joblib.
- **API REST:** Interfaz para predicción y reentrenamiento.

El frontend permite a cualquier usuario ingresar un texto noticioso, obtener una predicción de veracidad (FAKE o REAL) junto con su probabilidad, visualizar detalles como palabras clave, análisis emocional y confiabilidad de fuente. Adicionalmente, un usuario experto puede cargar nuevas noticias etiquetadas para reentrenar el modelo directamente desde la interfaz o mediante scripts si lo desea.

---

### Despliegue e integración

La aplicación puede ser integrada en flujos de trabajo de redacción o verificación mediante:

- Un panel web interno para uso de periodistas.
- Conexión con una base de datos de artículos para análisis automatizado.
- Exportación de reportes o logs para auditoría.

---

### Riesgos para el usuario

- **Falsa confianza en predicciones:** Aunque el modelo ha sido entrenado con una base real, no sustituye el juicio humano. Puede haber falsos positivos o negativos.
- **Cambio en patrones de desinformación:** Si el modelo no se reentrena regularmente, puede quedar desactualizado frente a nuevas narrativas falsas.
- **Privacidad:** Aunque no se almacenan textos ingresados por defecto, es importante alertar al usuario sobre el uso de datos sensibles.

---

### Interacción con la aplicación

- El usuario final puede:
  - Ingresar noticias de forma manual o cargar ejemplos.
  - Ver un resumen detallado de la predicción: probabilidad, análisis emocional, palabras clave.
  - Exportar o guardar análisis a su historial.
  - Ejecutar reentrenamiento cargando nuevas noticias etiquetadas.

- El usuario experto puede:
  - Visualizar métricas de desempeño del nuevo modelo.
  - Versionar modelos automáticamente tras cada reentrenamiento.
  - Auditar logs y revisar entradas de predicciones previas (si habilitado).

---

### Capturas de pantalla 

<img width="1301" alt="image" src="https://github.com/user-attachments/assets/8fc10257-6a2e-4add-a42b-8a1ff1f885e1" />
<img width="1241" alt="image" src="https://github.com/user-attachments/assets/ef868d93-9381-470b-ac96-4d3748dc0afa" />
<img width="1086" alt="image" src="https://github.com/user-attachments/assets/a8afc455-ef7d-4dd8-97aa-ddb5e97ad330" />

- Historial de análisis previos.
<img width="1161" alt="image" src="https://github.com/user-attachments/assets/a3a19c67-23eb-4c76-ab2e-40a40d1eb2d2" />

- Modeltraining
<img width="1207" alt="image" src="https://github.com/user-attachments/assets/b5604cf8-a280-40e2-8678-0c00d590d01b" />

