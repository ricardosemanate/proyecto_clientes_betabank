# proyecto_clientes_betabank
Modelo de Clasificación para predecir el abandono de clientes en servicios bancarios. Enfoque en métricas F1 y manejo de desequilibrio.
Predicción de Abandono de Clientes (Churn) en Servicios Bancarios

Problema de Negocio y Objetivo

Este proyecto aborda la pérdida de ingresos construyendo un modelo de clasificación binaria para predecir qué clientes tienen una alta probabilidad de abandonar un banco (Churn). El objetivo principal fue optimizar la capacidad de predicción en la clase minoritaria, que es la de mayor valor estratégico.

Desafío Técnico Central

El conjunto de datos presenta un severo desequilibrio de clases. Para resolverlo, se aplicó una técnica de remuestreo (sampling) para balancear el set de entrenamiento.

Resultados y Análisis Detallado

Se comparó el rendimiento de múltiples modelos de Machine Learning (ej. Random Forest, Árbol de Decisión) enfocándose en métricas de negocio críticas como el F1-Score y AUC-ROC (el objetivo era superar un F1 de 0.59).

Hallazgo Clave: El modelo seleccionado como el mejor logró un F1-Score final competitivo y demostró ser altamente efectivo en la identificación temprana de clientes propensos al churn.

Narrativa Completa: La técnica de remuestreo utilizada, la comparación de modelos, el análisis de la Curva ROC y la interpretación detallada de los resultados están explicados paso a paso en celdas Markdown dentro del archivo notebook.ipynb.

Stack Tecnológico

Lenguaje: Python

Librerías Clave: Pandas, NumPy, Scikit-learn, y librerías especializadas para el manejo de desequilibrio.
