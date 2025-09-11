# Seller Clustering Challenge

Este repositorio contiene una solución completa al desafío de clusterización de sellers de e-commerce, que incluye análisis exploratorio de datos (EDA), generación de embeddings, modelado de clustering y un clasificador basado en LLM embeddings para tareas de scoring y onboarding de nuevos vendedores.

---

## 📌 Objetivos

- Analizar el comportamiento de los sellers en un marketplace.
- Agrupar vendedores en clústeres con características similares para generar estrategias comerciales personalizadas.
- Entrenar un clasificador semántico que prediga el clúster de un nuevo seller utilizando embeddings generados por un modelo LLM (sentence-transformers).

---

## 🚀 Instrucciones de Ejecución

1. Clonar el repositorio

   git clone https://github.com/melissa-pajaro/challenge_seller_clusterization.git
   cd challenge_seller_clusterization

2. Crear entorno virtual (opcional)

3. Instalar dependencias

   pip install -r requirements.txt

4. Entrar a Jupyter Notebook y correr los notebooks en orden:

    notebooks/EDA_Challenge.ipynb
    notebooks/Cluster_Models.ipynb

## 📂 Contenido

### `notebooks/EDA_Challenge.ipynb`

Contiene:
- Limpieza y transformación de los datos.
- Análisis de distribución de categorías, reputación, logística y condiciones de productos.
- Visualizaciones tipo Pareto y análisis de variables clave por vendedor.

### `notebooks/Cluster_Models.ipynb`

Incluye:
- Preprocesamiento (scaling, PCA).
- Entrenamiento del modelo de clustering jerárquico (`AgglomerativeClustering`).
- Evaluación con Silhouette Score.
- Clasificador semántico (`XGBoost`) basado en embeddings generados por `sentence-transformers`.

---

## 🧠 Modelos Utilizados

- **Clustering jerárquico:** Agrupa vendedores por similitud de características.
- **XGBoost Classifier:** Predice el clúster de un nuevo vendedor a partir de su información resumida.
- **SentenceTransformer (LLM):** Genera representaciones vectoriales de texto para títulos y categorías.

---

## 🛠️ Requisitos

pip install -r requirements.txt
