# TELECOM-X-ANALISIS-CHURN-2

# Telecom X — Análisis de Evasión de Clientes (Churn)

## Objetivo

Analizar el fenómeno de evasión de clientes (churn) a partir de datos demográficos, de servicios y de facturación, identificando patrones que apoyen estrategias de retención. Además, construir modelos predictivos para anticipar la pérdida de clientes y priorizar acciones estratégicas.

## Contenido del proyecto

- `datos_tratados.csv`: Dataset limpio y procesado listo para análisis y modelado.
- Notebook principal: `TelecomX_Churn_Analysis.ipynb`
  - Extracción y limpieza de datos
  - Feature Engineering: `Cuentas_Diarias` y variables categóricas
  - Estandarización y transformación
  - Análisis Exploratorio de Datos (EDA)
  - Modelos predictivos (Logistic Regression y Random Forest)
  - Evaluación y métricas
  - Visualización de importancia de variables
  - Insights y recomendaciones estratégicas

## Librerías utilizadas

- `pandas`, `numpy` → manipulación de datos
- `matplotlib`, `seaborn` → visualización
- `scikit-learn` → modelado predictivo y métricas

## Metodología

1. **Preparación de datos**
   - Eliminación de filas con valores nulos en la variable objetivo
   - Eliminación de columnas irrelevantes (`customerID`)
   - Conversión de variables categóricas a numéricas (One Hot Encoding)
   - Escalamiento de variables numéricas

2. **Análisis Exploratorio de Datos (EDA)**
   - Distribución de churn
   - Relación entre churn y variables categóricas (contrato, pago, servicios)
   - Distribución de variables numéricas según churn (tenure, cargos, total gastado)

3. **Modelado predictivo**
   - **Logistic Regression**: primer modelo base
   - **Random Forest Classifier**: modelo avanzado para mejorar recall en churn
   - Evaluación con métricas de precision, recall, f1-score, accuracy
   - Matriz de confusión y feature importance

4. **Insights estratégicos y recomendaciones**
   - Priorización de clientes de riesgo
   - Identificación de factores que aumentan o reducen churn
   - Sugerencias de retención proactiva

## Cómo usar el notebook

1. Clonar el repositorio
2. Abrir `TelecomX_Churn_Analysis.ipynb` en Jupyter o Google Colab
3. Ejecutar todas las celdas (`Runtime → Run All` en Colab)
4. Explorar análisis, gráficos, métricas y recomendaciones
