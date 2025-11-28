# Daily Scrum – Viernes 29 de noviembre de 2025

### Asistentes: 
Yeder, Andrés, Mónica y Alfonso 

### Tema principal:
Modelos escogidos:
  - Mónica: ML LogisticRegression
  - Yeder: Linear SVM (LinearSVC)
  - Alfonso: Naive Bayes Multinomial
  - Andrés: RoBERTa-base

### Revisión actividades anteriores:
- División de los modelos. Con tres clásicos consideramos que será suficiente.

### Actividades de hoy:
- Mergeo a la rama dev para trabajar en común:
  - Notebook de EDA: eda.ipynb
  - Notebook de preprocesado:  preprocessing_eda.ipynb
  - Notebook de comparación de modelos: comparison_models.ipynb

- A partir de aquí, con el preprocesado:  trasnformamos el dataset original en una versión "clean"
lista para:
  - Modelos **clásicos** (TF-IDF + regresión logística, SVM, etc.).
  - Modelos **modernos** (transformers tipo BERT).
  - Guardado del dataset limpio: `data/preprocessing_data/youtoxic_english_1000_clean.csv`.

- Cada miembro, trabajará en un modelo y obtendrá un JSON con la misma estructura para que el notebook de comparación de modelos (*`comparison_models.ipynb`*), permita comparar las métricas y escoger el mejor modelo para este dataset.

- La estructura del JSON es la definida en la daily anterior.
- Estado y revisión de tareas. Creación y asignación de nuevas.

