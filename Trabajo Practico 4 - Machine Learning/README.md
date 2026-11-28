# Trabajo Practico 4 - Machine Learning

Evaluacion final: Implementacion de un modelo de Machine Learning (20%).

## Entregables

| Entregable | Donde esta |
|---|---|
| Notebook con el desarrollo de la practica | `01_ML_Prediccion_Supervivencia.ipynb` (esta carpeta) |
| Presentacion en diapositivas | https://claude.ai/artifact/P2e7yVCGjtpx1z2U3Szqfs (editable, descargable en PDF o PPTX desde la pagina) y copia en PDF ya en el repo: `presentacion_y_guion/Presentacion_ML_Prediccion_Supervivencia.pdf` |
| Guion para el video (4 personas) | `presentacion_y_guion/Guion_Video_ML_4_Personas.pdf` (tambien en el Escritorio) |
| Pestaña "Machine Learning" en el dashboard | `dashboard_streamlit/app.py` (en la raiz del repo) |

## Resultados reales del modelo

El notebook ya corrio en Databricks. Resultados sobre el conjunto de prueba (529.102 empresas,
entrenado con 2.121.966):

| Metrica | Valor |
|---|---|
| AUC-ROC | 0.804 |
| Accuracy | 77.9% |
| F1-score | 0.796 |
| Recall canceladas | 65.1% |

Importancia de variables (Random Forest), de mayor a menor peso:

| Variable | Importancia |
|---|---|
| Antiguedad (años) | 0.409 |
| Camara de comercio | 0.289 |
| Tipo de organizacion juridica | 0.284 |
| Actividad economica (CIIU) | 0.018 |
| Es proveedor del Estado | 0.0003 |

**Hallazgo a destacar:** en el TP3, ser proveedor del Estado parecia una de las variables mas
asociadas con la supervivencia. Aqui, compitiendo contra las demas variables dentro del modelo,
su peso real es casi nulo -lo mas probable es que esa relacion la explicara en realidad la
antiguedad de la empresa. El modelo no invalida el TP3, lo complementa: separa correlacion
descriptiva de peso predictivo real.

Estos numeros ya estan reflejados en la presentacion, el guion del video y la pestaña "Machine
Learning" del dashboard (que los lee en vivo desde `datos_empresas.ml`).

## Pendiente

1. Grabar el video siguiendo el guion de las 4 personas (`presentacion_y_guion/Guion_Video_ML_4_Personas.pdf`).

## Por que Random Forest (resumen)

El ejemplo del profesor (K-Means) es un modelo no supervisado, apropiado cuando no existe una
etiqueta conocida. Aqui si existe (`es_activa`), asi que el problema correcto es clasificacion
supervisada. Random Forest se eligio porque maneja bien las variables categoricas de alta
cardinalidad del proyecto (camaras de comercio, divisiones CIIU, formas juridicas), no asume
relaciones lineales, y da importancia de variables de forma nativa -necesaria para interpretar el
resultado, no solo predecir. El detalle completo de la justificacion esta en la primera celda del
notebook y en las diapositivas 2 y 3 de la presentacion.
