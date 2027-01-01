# Análisis de depresión estudiantil

Proyecto académico de análisis exploratorio y comparación de modelos de clasificación con Python. El notebook organiza la carga y validación de datos, el análisis descriptivo y la comparación de modelos mediante pipelines y validación cruzada.

> Uso educativo. No es una herramienta clínica ni sirve para diagnosticar o evaluar personas. Las asociaciones observadas son descriptivas y no implican causalidad.

## Dataset

- Dataset público: [Student Depression Dataset — Kaggle](https://www.kaggle.com/datasets/adilshamim8/student-depression-dataset).
- Notebook de referencia del trabajo original: [Student Depression Dataset — Kaggle Notebook](https://www.kaggle.com/code/erimsaholut/student-depression-dataset/notebook).
- El CSV no se incluye. El notebook busca una copia local llamada `Student_Depression_Dataset.csv`; si no la encuentra, intenta descargar el dataset con KaggleHub.
- Revisa la licencia y las condiciones del dataset en Kaggle antes de redistribuir los datos.

## Archivos

- `analisis_depresion_estudiantil.ipynb`: notebook para ejecutar el análisis.
- `requirements.txt`: dependencias para ejecutarlo localmente.
- `.gitignore`: excluye CSV, cachés y entornos locales.

## Cómo ejecutar

En Google Colab, abre el notebook y ejecuta las celdas en orden. La primera vez puede instalar KaggleHub y descargar los datos.

En local:

```bash
python -m pip install -r requirements.txt
jupyter lab analisis_depresion_estudiantil.ipynb
```

También puedes colocar el CSV junto al notebook. El cargador lo prioriza frente a la descarga.

## Método

1. Revisión de dimensiones, valores faltantes y distribución de `Depression`.
2. Exploración descriptiva de asociaciones con variables académicas y de estilo de vida.
3. Partición estratificada de entrenamiento y prueba.
4. Comparación de regresión logística, Random Forest, árbol de decisión y KNN con pipelines y validación cruzada de cinco folds.
5. Selección por F1 macro promedio en entrenamiento y evaluación final en la partición de prueba.

Las métricas se generan al ejecutar el notebook; no se fijan aquí porque el preprocesamiento se reorganizó respecto del análisis inicial.
