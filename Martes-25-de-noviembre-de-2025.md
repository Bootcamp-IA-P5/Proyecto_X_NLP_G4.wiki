# Daily Scrum – Martes 25 de noviembre de 2025

### Asistentes: 
Yeder, Andrés, Mónica y Alfonso 

### Tema principal:
Revisión evolución de EDA

### Revisión actividades anteriores:
- Análisis del EDA realizado por Mónica 
- Creación/asignación nuevas tareas

### Actividades de hoy:
- Conflictos encontrados en librerías. Se descarta por el momento el uso de la librería es-core-news-sm==3.1.0. Nos centraremos para el MVP que los modelos detecten el lenguaje inglés. Para la traducción de emojis a texto, usaremos la librería emoji y que por defecto el módulo emoji.demojize determina el lenguaje como inglés aunque se podría especificar si más adelante queremos entrenar algún modelo para español.
- Realizar varios modelos clásicos, comparar según métricas y concluir con cuál nos quedaríamos. Después hacer también con un modeo o mediante una técnica moderna.
- Definición de pipelines:
### A) Pipeline típico para modelos clásicos (TF-IDF, SVM, LogisticRegression)
1. EDA (Notebook 01)
	- Entender datos, distribución, longitud, desbalanceo, etc.
2. Preprocesamiento básico (Notebook 02)
        - clean_text sobre Text:
           * emoji → texto 
           * lowercase
           * eliminar URLs, menciones, hashtags, saltos de línea…
        - (Opcional) normalización extra (acentos, repeticiones de caracteres).
        - Guardar CSV limpio con text_clean.
3. Modelado clásico (Notebook 03 – baseline)
        - Sobre text_clean:
             - Tokenización + stopwords + (opcional) stemming/lemmatización.  
                     * Esto se puede dejar “implícito” si se usa CountVectorizer / TfidfVectorizer, que ya tokenizan, y simplemente se le pasaría una lista de stopwords.
             - Vectorización:
                      * CountVectorizer / TfidfVectorizer.
	     - Probar varios modelos:
                      * Logistic Regression, Linear SVM, Naive Bayes…
      - Evaluar métricas (F1, accuracy, recall de clase tóxica, etc.).
      - Elegir baseline.
4. Modelos más complejos (ensembles, redes, transformers)
       - Misma entrada (text_clean) pero pipelines diferentes.

### B) Pipeline para Transformers / modelos modernos
1. EDA → igual.
2. Preprocesamiento básico:
      - No hacer cosas agresivas (no quitar stopwords, no stemming/lemas fuertes).
      - Sí: limpiar URLs, menciones, emojis → texto si quieres.
3. Modelado:
      - Dejamos que el tokenizer del modelo (BERT, RoBERTa, etc.) haga tokenización, subwords, normalización.
