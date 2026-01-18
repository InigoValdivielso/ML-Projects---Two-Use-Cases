# ML Projects - Two Use Cases

Este repositorio contiene dos proyectos de Machine Learning desarrollados como parte del curso de ML de la Universidad de Deusto (2025-2026).

## 📋 Proyectos Incluidos

### 1. Hotel Bookings - Análisis de Cancelaciones
**Notebook:** `MLProyectoHotel.ipynb`

**Descripción:**
Análisis y modelado de datos de reservas hoteleras con enfoque en la predicción y análisis de cancelaciones. Este proyecto utiliza técnicas de clustering y clasificación para entender patrones en los datos de reservas.

**Técnicas Aplicadas:**
- Clustering con KMeans
- Análisis de componentes principales (PCA)
- Regresión logística
- Máquinas de soporte vectorial (SVM)
- Análisis exploratorio de datos (EDA)

**Dataset:**
- Archivo: `hotel_bookings_LogRegresion_Clustering_PCA.csv`

**Librerías Principales:**
- pandas, numpy
- scikit-learn (clustering, preprocessing, model_selection, metrics)
- matplotlib, seaborn (visualización)
- plotly (visualizaciones interactivas)
- scipy (análisis estadístico)

---

### 2. Car Features and MSRP - Predicción de Precios
**Notebook:** `MLProyecto DatasetCoches.ipynb`

**Descripción:**
Modelado predictivo para estimar el precio de venta recomendado (MSRP) de automóviles basándose en características del vehículo. Incluye análisis exploratorio, ingeniería de características y comparación de modelos de regresión.

**Técnicas Aplicadas:**
- Preprocesamiento y limpieza de datos
- Ingeniería de características
- Regresión lineal
- Modelos de ensemble (Random Forest, Gradient Boosting, Extra Trees)
- Análisis de importancia de características
- Validación cruzada y búsqueda de hiperparámetros

**Dataset:**
- Archivo: `CarFeaturesAndMSRP_RLineal.csv`

**Librerías Principales:**
- pandas, numpy
- scikit-learn (preprocessing, ensemble, metrics, decomposition)
- matplotlib, seaborn (visualización)
- plotly (visualizaciones interactivas)
- category_encoders (codificación de variables categóricas)
- CatBoost (gradual boosting)
- SHAP (explicabilidad del modelo)
- rapidfuzz (matching de strings)

---

## 🚀 Cómo Usar

### Requisitos Previos
- Python 3.7+
- pip o conda

### Instalación de Dependencias

#### Opción 1: Usando pip
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn plotly category_encoders rapidfuzz catboost shap
```

#### Opción 2: Usando conda
```bash
conda install pandas numpy matplotlib seaborn scipy scikit-learn plotly category_encoders rapidfuzz catboost shap
```

### Ejecución

1. **Clonar o descargar el repositorio**
   ```bash
   git clone <repository-url>
   cd ProyectoML
   ```

2. **Abrir los notebooks en Jupyter**
   ```bash
   jupyter notebook
   ```

3. **Ejecutar las celdas**
   - Abrir `MLProyectoHotel.ipynb` o `MLProyecto DatasetCoches.ipynb`
   - Ejecutar las celdas en orden desde el inicio

### Notas Importantes
- Ambos notebooks están configurados con un `RANDOM_SEED = 42` para reproducibilidad
- Algunos notebooks contienen referencias a Google Colab (drive.mount). Estas líneas están comentadas y pueden ser ignoradas
- Los datasets necesarios deben estar en el mismo directorio que los notebooks

---

## 📊 Estructura del Análisis

### Proyecto Hotel
1. **Carga y exploración de datos**
2. **Análisis exploratorio (EDA)**
3. **Preprocesamiento y limpieza**
4. **Clustering (KMeans)**
5. **Análisis de componentes principales (PCA)**
6. **Modelado predictivo**
7. **Evaluación y métricas**

### Proyecto Coches
1. **Carga y preprocesamiento de datos**
2. **Análisis exploratorio (EDA)**
3. **Ingeniería de características**
4. **Comparación de modelos de regresión**
5. **Análisis de importancia de características**
6. **Validación y evaluación del modelo**

---

## 📈 Métricas y Evaluación

**Proyecto Hotel:**
- Matrices de confusión
- Métricas de clasificación (accuracy, precision, recall, F1-score)
- ROC-AUC
- Análisis de clustering (silhouette score)

**Proyecto Coches:**
- R² Score
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Importancia de características
- Validación cruzada

---

## 🔧 Tecnologías Utilizadas

- **Lenguaje:** Python 3
- **Análisis de Datos:** pandas, numpy
- **Machine Learning:** scikit-learn, CatBoost
- **Visualización:** matplotlib, seaborn, plotly
- **Estadística:** scipy
- **Explicabilidad:** SHAP
- **Encoding:** category_encoders
- **String Matching:** rapidfuzz

---

## 📝 Autor

Curso de Machine Learning - Universidad de Deusto (2025-2026)

---

## 📄 Licencia

Este proyecto está disponible bajo licencia MIT.

---

## 💡 Notas Adicionales

- Ambos proyectos utilizan validación cruzada estratificada para asegurar la robustez de los modelos
- Se aplican técnicas de escalado y normalización apropiadas
- Los modelos han sido optimizados mediante búsqueda de hiperparámetros (GridSearchCV, RandomizedSearchCV)
- Se incluyen visualizaciones detalladas para interpretabilidad

---

**Última actualización:** Enero 2026
