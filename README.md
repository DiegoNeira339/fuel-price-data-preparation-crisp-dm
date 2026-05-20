# 📊 Data Preparation & Inferential Analysis for Global Fuel Prices
### 🚀 CRISP-DM Methodology — Phase 3: Data Preparation

Este repositorio contiene el desarrollo completo de la **Fase 3 (Preparación de Datos)** bajo el marco metodológico **CRISP-DM**, aplicado al conjunto de datos global de precios de combustibles de Kaggle. El objetivo es optimizar la calidad de los datos y validar estructuralmente las variables predictoras mediante estadística inferencial antes de avanzar a la fase de modelado de Machine Learning.

---

## 🛠️ Ingeniería de Datos y Calidad (Data Cleansing)

En lugar de aplicar una limpieza superficial, el dataset fue sometido a una ingeniería estructural basada en el dominio del negocio:

* **Tratamiento de Datos Faltantes:** Se detectaron valores nulos en variables macroeconómicas críticas (`Inflation_Rate` y `GDP_Growth`). Se rechazó la eliminación de registros para preservar la representatividad. En su lugar, se implementó una **Imputación por Mediana Agrupada por Región**, respetando el contexto económico local y evitando sesgos por promedios globales extremos.
* **Gestión Estratégica de Outliers:** Mediante el método del **Rango Intercuartílico (IQR)**, se identificaron precios atípicos severamente elevados (> 1.4 USD/L). **Decisión de Negocio:** Se optó por mantener los outliers dentro del dataset. Eliminar estos registros privaría al modelo predictivo de capturar la volatilidad real del mercado causada por crisis geopolíticas e históricas disrupciones de oferta.

---

## 📈 Validación Inferencial (Significancia Estadística)

Para garantizar que el modelo predictivo final no aprenda de ruido aleatorio, se ejecutaron tres pruebas estadísticas robustas que arrojaron una significancia total (p-valor = 0.0000):

1.  **T-Test de Independencia:** Validó matemáticamente que las crisis internacionales provocan un desplazamiento positivo, masivo y estadísticamente significativo en la media del precio del combustible.
2.  **Análisis de Varianza (ANOVA):** Confirmó que la ubicación geográfica es un factor estructural y predictor fundamental en la variabilidad del precio minorista global, obteniendo un **Estadístico F = 742.38** y un **p-valor = 0.0**.
3.  **Chi-Cuadrado de Pearson:** Demostró una relación de dependencia absoluta entre la variable categórica `Region` y la frecuencia de eventos (`Event_Flag`), identificando sesgos de vulnerabilidad regional ante riesgos geopolíticos.

---

## 🧬 Transformación de Variables

* **Escalado Estructural:** Enfoque en `StandardScaler` para normalizar magnitudes heterogéneas (USD/L vs. porcentajes de inflación), centrando la media en 0 y la desviación estándar en 1.
* **Validación de Drivers:** La matriz de correlación y el diagrama de dispersión confirmaron una fuerte relación lineal positiva (**0.72**) entre el precio del crudo y el producto minorista, consolidando al barril como el predictor principal para la fase de modelado.

---

## 🎯 Conclusión Clave

> El paso de una observación descriptiva superficial a una indagación estadística profunda es lo que blinda este proyecto. **Usamos T-Test, ANOVA y Chi-Cuadrado para asegurar que las variables elegidas tienen significancia estadística verdadera. Esto garantiza que nuestro modelo de Machine Learning en la siguiente fase no aprenda de ruido o datos aleatorios, sino de patrones reales de mercado válidos matemáticamente."**

---

## 📂 Contenido del Repositorio

* 📁 `notebooks/`: Script completo documentado en Python con la limpieza y pruebas estadísticas.
* 📁 `docs/`: Informe técnico de ingeniería de datos en formato PDF y presentación comercial.

---
*Desarrollado bajo el marco académico de la Escuela de Informática y Telecomunicaciones — Duoc UC.*