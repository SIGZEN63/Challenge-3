#Análisis Predictivo de Cancelación – Telecom X Challenge Python - SZENTENO

Objetivo: Desarrollar modelos predictivos capaces de anticipar la cancelación (Churn) de clientes en Telecom X, utilizando el dataset oficial en formato JSON desde la API de GitHub.

El análisis considera:
- Preparación y preprocesamiento de datos (limpieza, encoding, normalización).
- Verificación de balance de clases (Churn).

Entrenamiento de dos modelos:
  - Regresión Logística (con normalización).
  - Random Forest (sin normalización).
- Evaluación de modelos con métricas: Accuracy, Precisión, Recall, F1-score y Matriz de Confusión.

Interpretación de resultados:
- Importancia de variables (Random Forest).
- Coeficientes más relevantes (Regresión Logística).
- Conclusión estratégica con factores clave que influyen en la cancelación y recomendaciones de retención.

Estructura del repositorio:
- Challenge3.ipynb → Notebook principal en Google Colab con el desarrollo por secciones (1 a 6).
- README.md → Este archivo.

Ejecución:
1. Abrir el archivo Challenge3.ipynb en Google Colab.  
2. Iniciar con "Ejecutar Todo".  
3. Visualizar métricas, gráficos de interpretación y conclusiones en el notebook.

Resultados principales:
- La Regresión Logística logró un desempeño competitivo, destacando en recall gracias al balanceo de clases.  
- El Random Forest mostró mejor capacidad interpretativa, resaltando la importancia de gasto mensual, tipo de contrato y servicios adicionales.  
- El modelo seleccionado se determinó en base al F1-score, como métrica más adecuada en datasets desbalanceados.

Recomendación:  
Focalizar estrategias en clientes con contratos mensuales y alto gasto, incentivando planes de mayor plazo y promoviendo la contratación de servicios de valor agregado (OnlineSecurity, TechSupport, etc.).
