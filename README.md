# 🩺 Diabetes Classifier — Random Forest

> Modelo de clasificación binaria con Random Forest para predecir si un paciente tiene diabetes a partir de datos médicos del Instituto Nacional de Diabetes y Enfermedades Digestivas y Renales (NIDDK).

---

## 📋 Tabla de contenidos

- [Descripción](#descripción)
- [Dataset](#dataset)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Tecnologías](#tecnologías)
- [Pipeline del proyecto](#pipeline-del-proyecto)
- [Resultados](#resultados)
- [Cómo ejecutar](#cómo-ejecutar)
- [Conclusiones](#conclusiones)

---

## Descripción

Este proyecto aborda un problema de **clasificación binaria supervisada**: predecir si un paciente tiene o no diabetes (`Outcome`: 0 = No diabetes, 1 = Diabetes) a partir de variables médicas y personales.

El flujo completo incluye un **EDA detallado** (notebook separado), seguido de un **pipeline de ML** con Random Forest, optimización de hiperparámetros con GridSearchCV y comparativa entre modelo base y modelo con balanceo de clases.

**Variable objetivo:** `Outcome`

---

## Dataset

- **Fuente:** Instituto Nacional de Diabetes y Enfermedades Digestivas y Renales (NIDDK)
- **Archivo raw:** `data/raw/diabetes-data.csv`
- **Archivo procesado (post-EDA):** `data/processed/diabetes_eda.csv`
- **Dimensiones originales:** 768 filas × 9 columnas
- **Dimensiones tras limpieza:** 768 filas × 7 columnas
- **Tipos de datos:** `float64` (2), `int64` (7)
- **Nulos:** Ninguno · **Duplicados:** Ninguno

### Variables

| Variable | Tipo | Descripción |
|---|---|---|
| `Glucose` | Numérica | Concentración de glucosa en plasma (test oral 2h) |
| `BloodPressure` | Numérica | Presión arterial diastólica (mm Hg) |
| `BMI` | Numérica | Índice de masa corporal |
| `Pregnancies` | Numérica | Número de embarazos |
| `DiabetesPedigreeFunction` | Numérica | Riesgo hereditario de diabetes |
| `Age` | Numérica | Edad del paciente |
| `Outcome` ⭐ | Binaria | 0 = No diabetes · 1 = Diabetes |

> **Columnas eliminadas en EDA:** `SkinThickness` e `Insulin` (>50% valores a 0, datos probablemente no recogidos).

---

## Estructura del proyecto

```
Cchico_RandomForest23/
├── data/
│   ├── raw/
│   │   ├── diabetes-data.csv              # Dataset original
│   │   └── EDA Diabetes.ipynb             # Notebook de análisis exploratorio
│   └── processed/
│       └── diabetes_eda.csv               # Dataset limpio (salida del EDA)
├── models/
│   └── diabetes-random-forest.pkl         # Modelo final guardado
├── ML-RandomForest-Diabetes.ipynb         # Notebook principal de ML
├── requirements.txt
├── .env.example
└── .gitignore
```

---

## Tecnologías

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-EDA-150458?logo=pandas)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?logo=scikit-learn)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)

- `pandas`, `numpy` — manipulación de datos
- `matplotlib`, `seaborn` — visualizaciones, histogramas y heatmaps de correlación
- `scikit-learn` — RandomForestClassifier, GridSearchCV, DummyClassifier, métricas
- `pickle` — serialización del modelo final

---

## Pipeline del proyecto

```
EDA Notebook (data/raw/)
  └── Limpieza, análisis de variables y correlaciones
          ↓
  diabetes_eda.csv  (data/processed/)
          ↓
ML Notebook (ML-RandomForest-Diabetes.ipynb)
  │
  ├── (0) Imports
  ├── (1) Lectura de datos procesados
  ├── (2) Split Train / Test (80/20, stratify=y, random_state=42)
  │         └── Baseline con DummyClassifier
  ├── (3) Modelo inicial Random Forest (random_state=18)
  │         └── Visualización de 4 árboles individuales
  │         └── Optimización con GridSearchCV (cv=5)
  ├── (4) Métricas
  │         ├── Feature Importance
  │         ├── Overfitting Analysis (Train vs Test accuracy)
  │         ├── Classification Report
  │         └── Matriz de Confusión
  ├── (5) Comparación de modelos
  │         ├── RF Base
  │         ├── RF Balanced (class_weight='balanced')
  │         └── ROC Curve + AUC
  └── (6) Guardado del modelo final (.pkl)
```

---

## Resultados

### Matriz de confusión — Modelo base

|  | Predicho: No (0) | Predicho: Sí (1) |
|---|---|---|
| **Real: No (0)** | 87 ✅ | 13 ❌ |
| **Real: Sí (1)** | 25 ❌ | 29 ✅ |

### Comparativa de modelos

| Modelo | Accuracy | Precision (diabetes) | Recall (diabetes) | F1-score |
|---|---|---|---|---|
| Random Forest Base | 0.75 | 0.68 | 0.52 | 0.59 |
| **Random Forest Balanced** | **0.73** | **0.60** | **0.74** | **0.66** |

> ✅ **Modelo seleccionado:** `Random Forest Balanced` (`class_weight='balanced'`), guardado como `diabetes-random-forest.pkl`.  
> En contexto médico, el **recall** es la métrica prioritaria: el modelo balanceado detecta el **74% de los pacientes con diabetes** frente al 52% del modelo base, reduciendo significativamente los falsos negativos.

### Variables más relevantes (Feature Importance)

Las variables con mayor peso predictivo son **Glucose**, **BMI**, **Age**, **DiabetesPedigreeFunction** y **Pregnancies**, en línea con los factores de riesgo clínicos conocidos.

---

## Cómo ejecutar

```bash
# 1. Clonar el repositorio
git clone <url-del-repo>
cd Cchico_RandomForest23

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Ejecutar primero el EDA (opcional, el CSV procesado ya está incluido)
jupyter notebook "data/raw/EDA Diabetes.ipynb"

# 4. Ejecutar el notebook de ML
jupyter notebook ML-RandomForest-Diabetes.ipynb
```

> El dataset raw debe estar en `data/raw/diabetes-data.csv`. El archivo procesado `data/processed/diabetes_eda.csv` ya está incluido en el repositorio.

---

## Conclusiones

- El **Random Forest con balanceo de clases** es el modelo más adecuado para este problema médico, priorizando la detección de casos positivos (recall) sobre la exactitud global.
- La **glucosa** es el predictor más determinante, seguida del BMI y la edad, coherente con la literatura médica.
- El desbalance de clases (más pacientes sanos que diabéticos) es un factor crítico que debe gestionarse explícitamente para evitar que el modelo ignore la clase minoritaria.
- Este tipo de clasificador puede ser útil como **herramienta de cribado preliminar**, aunque no sustituye un diagnóstico clínico.

---

> Proyecto desarrollado como parte del aprendizaje en Machine Learning supervisado — Clasificación con Random Forest.
