# 📚 Recomendador semántico de libros.

Un recomendador de libros que utiliza modelos abiertos de Hugging Face.

Dataset: https://www.kaggle.com/datasets/dylanjcastillo/7k-books-with-metadata

##  Descripción

El proyecto está estructurado en cinco componentes clave:

* **Limpieza de datos de texto:** Procesamiento preliminar y preparación del dataset (código disponible en el notebook `data-exploration.ipynb`).
* **Búsqueda semántica (vectorial):** Conceptos esenciales de búsqueda vectorial y construcción de una base de datos indexada (código disponible en el notebook `vector-search.ipynb`). Este motor permite a los usuarios encontrar los libros más similares utilizando consultas en lenguaje natural (por ejemplo: *"un libro sobre una persona que busca venganza"*).
* **Clasificación de texto con LLMs (Zero-Shot):** Categorización inteligente de los libros sin necesidad de reentrenamiento (código disponible en el notebook `text-classification.ipynb`). Esto nos permite etiquetar el contenido como "ficción" o "no-ficción", creando una faceta de búsqueda para que el usuario pueda filtrar los resultados.
* **Análisis de sentimiento y extracción de emociones:** Uso de modelos de lenguaje para identificar el perfil emocional de cada sinopsis (código disponible en el notebook `sentiment-analysis.ipynb`). Gracias a esto, los usuarios pueden ordenar las recomendaciones según el tono del libro (si es alegre, triste, de suspenso, etc.).
* **Desarrollo de la aplicación web:** Creación de una interfaz gráfica e interactiva con Gradio para que cualquier usuario pueda interactuar con el recomendador y recibir sugerencias en tiempo real (código disponible en el script `gradio-dashboard.py`).





                      
## Estructura del Proyecto

```text
├── books_cleaned.csv           # Lo crea data-exploration.ipynb
├── books_with_categories.csv   # Lo crea text_classification.ipynb
├── books_with_emotions.csv     # Lo crea sentiment-analysis.ipynb
├── cover-not-found.jpg         # Imagen de respaldo para libros sin portada
├── data-exploration.ipynb      # Notebook: Exploración y análisis inicial de los datos
├── text_classification.ipynb   # Notebook: Clasificación de texto y embeddings iniciales
├── sentiment-analysis.ipynb    # Notebook: Modelo de asignación de tonos emocionales
├── vector-search.ipynb         # Notebook: Prototipo y pruebas de la búsqueda vectorial
├── tagged_description.txt      # Archivo de texto plano indexado para ChromaDB
└── gradio-dashboard.py         # Script principal de la aplicación web (Gradio UI)
```

## Instalación

Clonar repositorio:

```bash
git clone <repo-url>
cd book-recommender
```

Crear entorno virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Instalar dependencias:

```bash
pip install -r requirements.txt
```

## Ejecutar el proyecto

Comando:

```bash
python gradio-dashboard.py
```

Abrir en el navegador:

```text
http://127.0.0.1:7860
```
## Nota

Este proyecto ya incluye los datos procesados necesarios para ejecutar la aplicación.
Los notebooks (.ipynb) se incluyen únicamente con fines de documentación del proceso de desarrollo, pero no son necesarios para ejecutar la app.