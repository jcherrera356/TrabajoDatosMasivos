# Trabajo Practico 4 - Machine Learning

Evaluacion final: Implementacion de un modelo de Machine Learning (20%).

## Entregables

| Entregable | Donde esta |
|---|---|
| Notebook con el desarrollo de la practica | `01_ML_Prediccion_Supervivencia.ipynb` (esta carpeta) |
| Presentacion en diapositivas | https://claude.ai/artifact/P2e7yVCGjtpx1z2U3Szqfs (editable, descargable en PDF o PPTX desde la pagina) y copia en PDF ya en el repo: `presentacion_y_guion/Presentacion_ML_Prediccion_Supervivencia.pdf` |
| Guion para el video (4 personas) | `presentacion_y_guion/Guion_Video_ML_4_Personas.pdf` (tambien en el Escritorio) |
| Pestaña "Machine Learning" en el dashboard | `dashboard_streamlit/app.py` (en la raiz del repo) |

## Pendiente antes de grabar el video

1. **Correr el notebook en Databricks.** Yo (el asistente) no puedo ejecutar PySpark/Spark MLlib
   por fuera de Databricks -solo valido SQL en vivo contra el warehouse. El notebook esta
   completo y listo para correr, pero los numeros reales (AUC, accuracy, F1, importancia de
   variables) solo existen despues de correrlo.
2. Una vez corrido, el notebook persiste las metricas en `datos_empresas.ml.de_metricas_modelo`
   y `datos_empresas.ml.de_importancia_variables`. La pestaña "Machine Learning" del dashboard
   los lee en vivo automaticamente -no hace falta tocar el codigo del dashboard.
3. **Completar los valores entre corchetes** `[__]` en la presentacion (diapositivas "Evaluacion"
   e "Interpretacion") y en el guion del video, con los numeros reales que arrojo el notebook.
4. Grabar el video siguiendo el guion de las 4 personas.

## Por que Random Forest (resumen)

El ejemplo del profesor (K-Means) es un modelo no supervisado, apropiado cuando no existe una
etiqueta conocida. Aqui si existe (`es_activa`), asi que el problema correcto es clasificacion
supervisada. Random Forest se eligio porque maneja bien las variables categoricas de alta
cardinalidad del proyecto (camaras de comercio, divisiones CIIU, formas juridicas), no asume
relaciones lineales, y da importancia de variables de forma nativa -necesaria para interpretar el
resultado, no solo predecir. El detalle completo de la justificacion esta en la primera celda del
notebook y en las diapositivas 2 y 3 de la presentacion.
