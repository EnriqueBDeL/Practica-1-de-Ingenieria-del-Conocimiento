<div align="center">

# 📈 PREDICCIÓN DE PRECIOS DE E-COMMERCE (ML)

### Práctica 1 - Ingeniería del Conocimiento

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Modelo](https://img.shields.io/badge/Modelo-Ridge_WLS-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completado-green?style=for-the-badge)
<br>

<p align="center">
  <b>Una solución de regresión supervisada para estimar el precio de productos de e-commerce.</b><br>
  Pipeline desarrollado en Google Colab con preprocesamiento no lineal, validación cruzada repetida y corrección por heterocedasticidad.
</p>

</div>

---

## 📋 Descripción del Proyecto

Este proyecto consiste en el desarrollo de modelos predictivos de Inteligencia Artificial mediante técnicas de regresión y preprocesamiento estadístico. El objetivo es predecir la variable objetivo `price` (en euros) a partir de características numéricas y categóricas de catálogo con valores perdidos y variabilidad de mercado.

El sistema cuenta con un flujo reproducible en Google Colab (`ic_practica_1_mejorada_v6_definitivo.py`) que integra análisis exploratorio, ingeniería de características, ajuste de hiperparámetros y exportación del fichero final `submission.csv` para su evaluación mediante RMSE.

---

## ⚙️ Arquitectura y Despliegue

El proyecto está diseñado bajo un **pipeline por etapas**, separando claramente la exploración de datos, el preprocesamiento, el ajuste con validación y la inferencia sobre el conjunto de prueba sin etiquetas.

Para garantizar la reproducibilidad y correcta ejecución en Google Colab o en local, el sistema contempla la siguiente infraestructura:

| Componente | Tecnología | Función Principal / Requisito |
| :---: | :---: | :--- |
| **Entorno** | Google Colab | Ejecución del notebook/script, visualización de gráficos y generación de salidas. |
| **Datos** | `train*.csv` / `test*.csv` | Conjuntos con `id`, variables predictoras y `price` disponible solo en entrenamiento. |
| **Preprocesamiento** | `OneHotEncoder` / `SplineTransformer` | Codificación categórica, splines cúbicos por cuantiles e interacciones escaladas. |
| **Modelo** | `Ridge` (WLS en `log(price)`) | Ajuste en dos pasos con varianza residual por marca y factor de Duan. |
| **Validación** | `RepeatedKFold` (5×5) / Holdout | Evaluación cruzada repetida y reserva del 20 % con métricas RMSE, MAE, R², MSE y MAPE. |

---

## 🚀 Funcionalidades

El sistema está dividido en las fases principales del enunciado y su implementación V6. Las funcionalidades implementadas incluyen:

### 🔍 Análisis Exploratorio (EDA)
- [x] **Calidad de datos:** Revisión de esquemas, tipos, valores nulos y duplicados en `id` y filas.
- [x] **Variable objetivo:** Análisis de `price` y `log(price)` (asimetría, media, mediana, histogramas y boxplots).
- [x] **Relaciones:** Estudio por categoría, gama de marca (`brand_tier`), variables numéricas y matriz de correlaciones.

### 🧠 Pipeline y Modelado (V6)
- [x] **Transformaciones:** Uso de `log1p`, indicador de envío gratuito (`shipping_cost == 0`) y splines en variables numéricas.
- [x] **Interacciones:** Términos escalados de `brand`, `season` y `category` con variables clave.
- [x] **Regresión ponderada:** Ajuste `Ridge` (WLS) por marca y corrección de sesgo (smearing de Duan).

### 📊 Validación y Entrega
- [x] **Hiperparametrización:** Comparativa de configuraciones (`n_knots`, `alpha`, `inter_scale`, `interactions`) y selección final.
- [x] **Integridad:** Comprobaciones de forma, unicidad de `id`, valores finitos y positivos.
- [x] **Exportación:** Generación de `submission.csv` y comprobación en la web de prueba de la asignatura (si está disponible).

---

## 🛠️ Tecnologías y Herramientas

| Tecnología | Uso en el proyecto |
| :--- | :--- |
| **Python / Google Colab** | Entorno de desarrollo, ejecución del pipeline y experimentación. |
| **pandas / NumPy** | Manipulación tabular, álgebra matricial y transformaciones. |
| **scikit-learn** | Codificación, splines, escalado, Ridge, validación y métricas. |
| **Matplotlib / Seaborn** | Gráficos del EDA, correlaciones y residuos fuera de fold. |
| **threadpoolctl** | Control de hilos durante el entrenamiento. |

---

## 👥 Autores

<div align="center">

  <table>
    <tr>
      <td align="center">
        <a href="https://github.com/EnriqueBDeL">
          <img src="https://github.com/EnriqueBDeL.png" width="100px;" alt="Foto Enrique"/><br>
          <sub><b>EnriqueBDeL</b></sub>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/Agata-gp">
          <img src="https://github.com/Agata-gp.png" width="100px;" alt="Foto Agata"/><br>
          <sub><b>Agata-gp</b></sub>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/jmorote-debug">
          <img src="https://github.com/jmorote-debug.png" width="100px;" alt="Foto Jorge"/><br>
          <sub><b>jmorote-debug</b></sub>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/santiloc">
          <img src="https://github.com/santiloc.png" width="100px;" alt="Foto Santiago"/><br>
          <sub><b>santiloc</b></sub>
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/ispinana">
          <img src="https://github.com/ispinana.png" width="100px;" alt="Foto Isabel"/><br>
          <sub><b>ispinana</b></sub>
        </a>
      </td>
    </tr>
  </table>

  <br>
  <i>[ Desarrollado para la asignatura Ingeniería del Conocimiento, Grado en Ingeniería Informática, UCAM ]</i>
  
</div>

