# Predicción de Riesgo Crediticio con Machine Learning y Deep Learning

Este repositorio contiene el desarrollo completo del proyecto de tesis **“Predicción de Riesgos Crediticios en la Banca Chilena: un enfoque con Redes Neuronales Profundas”**, cuyo objetivo es evaluar y comparar modelos de *Machine Learning* y *Deep Learning* para la estimación del riesgo crediticio.

El trabajo se centra en la construcción de un pipeline reproducible que abarca desde el preprocesamiento de datos hasta la evaluación de modelos, utilizando métricas estándar en la industria financiera.

---

## 📌 Objetivo del proyecto

Desarrollar y evaluar modelos predictivos capaces de estimar el riesgo crediticio de clientes, comparando enfoques tradicionales de *Machine Learning* con una **Red Neuronal Profunda (DNN)**, con el fin de analizar mejoras en capacidad predictiva y generalización.

---

## 📊 Dataset

El proyecto utiliza:

- Dataset base con variables financieras y socioeconómicas relevantes.
- Variables numéricas y categóricas asociadas al comportamiento crediticio.
- División **train / test (80% / 20%)**.

> ⚠️ Nota:  
> Los datos completos y los artefactos generados durante el entrenamiento (por ejemplo, archivos `.pkl`) **no se incluyen en el repositorio** debido a restricciones de tamaño y buenas prácticas de versionamiento.  
> El repositorio contiene todo el **código necesario para reproducir los resultados**.

---

## 🧠 Modelos implementados

### Modelos Baseline
- Regresión Logística
- Otros modelos tradicionales de Machine Learning (según evaluación comparativa)

### Modelo Avanzado
- **Red Neuronal Profunda (DNN)**  
  - Arquitectura multicapa  
  - Optimización de hiperparámetros  
  - Regularización para mejorar generalización  

---

## 📈 Métricas de evaluación

Los modelos fueron evaluados utilizando métricas comúnmente empleadas en problemas de clasificación binaria y riesgo crediticio:

- Accuracy
- Precision
- Recall
- F1-score
- AUC – ROC

Los resultados se presentan en tablas comparativas y análisis estadísticos incluidos en la carpeta `data/`.

---

## 📂 Estructura del repositorio

```text
├── data/
│   ├── tablas descriptivas y métricas en formato CSV
│   └── resultados de entrenamiento y evaluación
│
├── notebooks/
│   └── análisis exploratorio y modelado
│
├── src/
│   ├── preprocesamiento
│   ├── entrenamiento de modelos
│   └── evaluación
│
├── .gitignore
├── README.md
