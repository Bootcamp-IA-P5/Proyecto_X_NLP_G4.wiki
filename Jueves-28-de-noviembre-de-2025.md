# Daily Scrum – Jueves 28 de noviembre de 2025

### Asistentes: 
Yeder, Andrés, Mónica y Alfonso 

### Tema principal:
EDA + preprocessing definitivos para avanzar con los modelos escogidos

### Revisión actividades anteriores:
- Se comprueba que existen columnas con todos sus valores a FALSE y otras con menos de 1% de variablilidad que meten ruido y no sirven para entrenamiento, por lo que vamos a proceder a eliminar esa columnas: 

### Actividades de hoy:
- Actualizamos EDA y preprocesing para dejarlo definitivo.
- En el notebook de preprocesado trasnformamos el dataset original en una versión "clean"
lista para:
  - Modelos **clásicos** (TF-IDF + regresión logística, SVM, etc.).
  - Modelos **modernos** (transformers tipo BERT).

  Objetivos:
  1. Eliminar duplicados y asegurar calidad del texto.
  2. Normalizar y limpiar el texto (menciones, emojis, números, etc.).
  3. Generar dos versiones de texto:
   - `text_basic`: limpieza suave, compatible con modelos modernos.
   - `text_classic`: texto normalizado para TF-IDF y similares.
  4. Crear *features* numéricas útiles (longitud, mayúsculas, exclamaciones, etc.).
  5. Seleccionar etiquetas útiles y descartar columnas sin información.
  6. Guardar un dataset limpio: `data/preprocessing_data/youtoxic_english_1000_clean.csv`.

- Entre las operaciones que realizamos en el preprocesado están:
   * Transformaciones aplicadas:
     ✓ Eliminación de textos duplicados.
     ✓ Limpieza básica del texto (text_basic):
        * Menciones, hashtags, saltos de línea.
        * Emojis convertidos a texto.
     ✓ Normalización avanzada y texto clásico (text_classic):
        * Minúsculas, sin números ni puntuación.
        * Stopwords en inglés eliminadas.
        * Lematización (WordNet).
     ✓ Features numéricas:
        * text_len_classic, word_count_classic.
        * uppercase_ratio, exclamation_count, hate_words_count.
     ✓ Selección de etiquetas Is...:
        * Eliminadas columnas constantes o con menos de 10 positivos.
        * Conservadas sólo etiquetas útiles para modelado.

Nota: No censuramos, por lo que no quitamos URL's. Sí quitamos el símbolo de '#' de hastag.

- Escogemos varios modelos clásicos para avanzar:
  - Mónica: LogisticRegression
  - Yeder: Linear SVM (LinearSVC)
  - Alfonso: Naive Bayes

- Cada miembro, trabajará en un modelo y obtendrá un JSON con la misma estructura para que otro notebook de comparación de modelos, permita comparar las métricas y escoger el mejor modelo para este dataset.

- La estructura del JSON será la siguiente:

Los json que se guarden en data/results y los pkls en models en la raíz del proyecto a la misma altura que backend y data
{
  "model_name": "logistic_regression_toxic_v1",
  "task": "binary_classification",
  "target_label": "IsToxic",
  "data": {
    "n_samples": 997,
    "n_features_text": 10000,
    "n_features_numeric": 5,
    "train_size": 0.8,
    "test_size": 0.2,
    "random_state": 42
  },
  "metrics": {
    "accuracy": 0.87,
    "precision": 0.85,
    "recall": 0.83,
    "f1": 0.84,
    "roc_auc": 0.91
  },
  "confusion_matrix": {
    "tn": 210,
    "fp": 30,
    "fn": 35,
    "tp": 222
  },
  "timestamp": "2025-11-27T21:45:00",
  "notes": "TF-IDF (1,2), max_features=10000; text_classic + 5 numeric features"
}
