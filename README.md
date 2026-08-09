# Minería de Datos — ATDF105

Repositorio del ramo Minería de Datos, Universidad Andrés Bello.

## Contenidos del curso

| Unidad | Temas |
|--------|-------|
| **I: Método Científico en la Ingeniería** | Formulación de investigación, enfoques cuantitativo/cualitativo, hipótesis, recolección y análisis de datos |
| **II: Preparación de la Información** | Fuentes de información, datos ruidosos y faltantes, reducción de dimensionalidad, PCA |
| **III: Aprendizaje Supervisado y No Supervisado** | Regresión lineal/logística, árboles de decisión, redes neuronales, clasificación bayesiana, SVM, k-vecinos, k-means, clustering jerárquico |
| **IV: Métricas de Evaluación** | Distancia, estandarización, AUC, entropía, purity, accuracy |

## Estructura del repositorio

```
Datasets/
├── adult.data                                    — Ingresos (UCI Adult)
├── adult/                                        — Dataset Adult completo
│   ├── Index, adult.data, adult.names, adult.test, old.adult.names
├── bank+marketing/                               — Dataset Bank Marketing
│   ├── bank-additional.zip, bank.zip
│   └── bank/ (bank-full.csv, bank-names.txt, bank.csv)
├── bank-full.csv                                 — Marketing bancario
├── WA_Fn-UseC_-Telco-Customer-Churn.csv          — Churn telecomunicaciones
└── datasets.ipynb                                — Guía de carga de datasets

Semana_01/
├── ATDF105_U1_T1.pdf                    — Contenido Unidad 1
├── Clase_01.pptx                        — Presentación clase
├── PDF0_Navegacion de Descargables.pdf  — Guía de navegación
└── Tema 1 U1 Ejemplo.docx               — Ejercicio práctico

Semana_02/
├── ATDF105_U1_T2.pdf                    — Contenido Unidad 1
├── Clase_02.pptx                        — Presentación clase
├── Ejemplo Semana 2.docx                — Ejercicio práctico
├── PDF2_Paso a Paso de Herramientas.pdf — Guía de herramientas
└── Semana_02_intro.docx                 — Introducción semanal

Semana_03/
├── ATDF105_U1_T3.pdf                    — Contenido Unidad 1
├── Clase_03.pptx                        — Presentación clase
├── Fase 2-semana3_intro.docx            — Introducción Fase 2
├── Notebook_01-Semana_03.ipynb          — EDA: Diabetes (Pima Indians)
└── PDF3_Analisis Exploratorio de Datos EAD.pdf — Material de apoyo

Semana_04/
├── ATDF105_U2_T1.pdf                    — Contenido Unidad 2
├── ATDF105_U2_T2.pdf                    — Contenido Unidad 2
├── ATDF105_U2_T3.pdf                    — Contenido Unidad 2
├── Clase_04.pptx                        — Presentación clase
├── Notebook_2-Semana_04.ipynb           — Regresión Lineal y Logística
├── PDF4_EAD en Modelo de Regresion...   — Material de apoyo
└── Semana 4 Intro.docx                  — Introducción semanal

Semana_05/
├── ATDF105_U2_T4.pdf                    — Contenido Unidad 2
├── Clase_05.pptx                        — Presentación clase
├── Intro Semana 5.docx                  — Introducción semanal
├── Notebook_3-Semana_05.ipynb           — PCA, Árboles y Redes Neuronales
└── PDF5_PCA y Modelo Arbol de...        — Material de apoyo

Semana_06/
├── ATDF105_U3_T5.pdf                    — Contenido Unidad 3 (NB)
├── ATDF105_U3_T6.pdf                    — Contenido Unidad 3 (SVM)
├── ATDF105_U3_T7.pdf                    — Contenido Unidad 3 (KNN)
├── Clase_06_beamer.pdf                  — Presentación clase (Beamer)
├── Clase_06_beamer.tex                  — Fuente LaTeX
├── Notebook_4-Semana_06.ipynb           — SVM, Naive Bayes y KNN
└── PDF6_ModeloMaquinaSoporteVectorial - Modelo Naive Bayes - KNN.pdf

Semana_07/
├── Clase_07_beamer.pdf                  — Presentación clase (Beamer)
├── Clase_07_beamer.tex                  — Fuente LaTeX
└── Notebook_5-Semana_07.ipynb           — K-Means y Clustering Jerárquico

Semana_08/
├── ATDF105_U4_T1.pdf                    — Contenido Unidad 4 (Métricas de evaluación)
├── Clase_08_beamer.pdf                  — Presentación clase (Beamer)
├── Clase_08_beamer.tex                  — Fuente LaTeX
├── Notebook_6-Semana_08.ipynb           — Evaluación de métricas (original)
├── Notebook_6-Semana_08_v2.0.ipynb      — Evaluación de métricas (v2.0, sin leakage, balanceado)
└── PDF8_Evaluación de Métricas de Rendimiento de Algoritmos.pdf — Material PDF8

Semana_09/
├── ATDF105_U4_T2.pdf                    — Contenido Unidad 4 (Métricas de distancia)
├── ATDF105_U4_T3.pdf                    — Contenido Unidad 4 (Estandarización)
├── Clase_09_beamer.pdf                  — Storytelling Pima Indians Diabetes (Beamer)
├── Clase_09_beamer.tex                  — Fuente LaTeX
└── PDF9_Storytelling de los Datos - Ejemplo de Insight de Proyecto.pdf — Material PDF9
```

## Notebooks

| Semana | Notebook | Tema | AE |
|--------|----------|------|----|
| 03 | `Notebook_01-Semana_03` | Análisis Exploratorio de Datos (EDA) — limpieza, transformación, visualización, pruebas de hipótesis | AE1 |
| 04 | `Notebook_2-Semana_04` | Regresión Lineal y Logística — modelado, estandarización, métricas de clasificación | AE2 |
| 05 | `Notebook_3-Semana_05` | PCA, Árboles de Decisión, Redes Neuronales — reducción de dimensionalidad y clasificación | AE2 |
| 06 | `Notebook_4-Semana_06` | SVM, Naive Bayes, KNN — clasificación supervisada con kernels, probabilidades y vecindad | AE2 |
| 07 | `Notebook_5-Semana_07` | K-Means y Clustering Jerárquico — segmentación no supervisada, codo, silueta, GAP | AE2 |
| 08 | `Notebook_6-Semana_08` | Evaluación de métricas — clasificación, regresión, ROC/AUC, validación cruzada, estandarización | AE2 |

## Evaluaciones

| Sem | Tipo | Actividad | AE | Ponderación |
|-----|------|-----------|----|-------------|
| 3 | Sumativa 1 | Control | AE1 | 7% |
| 4 | Sumativa 2 | Reporte limpieza de datos | AE2 | 10.5% |
| 7 | Sumativa 3 | Solemne 1 | AE2 | 14% |
| 9 | Sumativa 4 | Caso organizacional | AE3 | 14% |
| 11 | Sumativa 5 | Solemne 2 | AE3 | 17.5% |
| 12 | Sumativa 6 | Certificado Microsoft | AE3 | 7% |
| 13 | Examen | Final | Todos | 30% |

## Entorno

```bash
python -m venv .venv
source .venv/bin/activate
pip install numpy pandas scikit-learn matplotlib seaborn scipy jupyter
```

## Bibliografía

- EMC Education Services (2015). *Data Science & Big Data Analytics*
- Hernández Orallo et al. (2004). *Introducción a la minería de datos*
- Hernández Sampieri et al. (2018). *Metodología de la investigación*
- Shmueli, G. (2020). *Data Mining for Business Analytics* (Python)
