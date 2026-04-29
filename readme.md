# 📈 Reporte de Análisis: Predicción de Precios en el Mercado de Laptops

Este proyecto documenta el desarrollo y validación de una solución analítica para la estimación de precios de equipos portátiles. El objetivo central fue evaluar la viabilidad de un motor de cálculo que automatice la valoración de activos basándose en sus especificaciones técnicas de hardware.

---

## 🔍 Resumen de Hallazgos

El análisis concluye que es posible modelar el comportamiento de precios con una confianza del **87% (R² Score)** utilizando la arquitectura **Random Forest**. Tras la fase de preprocesamiento de datos y optimización de hiperparámetros mediante GridSearchCV, se determinó que el error promedio del sistema se sitúa en los **$153 USD**.

### Indicadores de Desempeño Final (Random Forest):
- **Explicación de Varianza (R²)**: 0.8655
- **Error Medio Absoluto (MAE)**: $152.81 USD
- **Error Porcentual Medio (MAPE)**: 19.30%

---

## 📊 Comparativa de Modelos Evaluados

Se realizó un benchmark comparativo bajo condiciones de validación cruzada para asegurar la reproducibilidad de los resultados:

| Modelo Evaluado | MAE Promedio (USD) | R² Score |
| :--- | :--- | :--- |
| **Random Forest (Optimizado)** | **$152.81** | **0.8655** |
| XGBoost | $155.26 | 0.8617 |
| Árbol de Decisión | $207.39 | 0.6966 |
| Regresión Lineal | $227.37 | 0.7366 |

---

## 💡 Conclusión y Selección Técnica

Tras la comparativa técnica, se ha seleccionado **Random Forest** como el mejor modelo. La justificación técnica se basa en su superioridad para manejar la variabilidad del mercado de laptops, logrando el error más bajo (MAE) y la mayor capacidad predictiva (R²) de entre todas las arquitecturas evaluadas.

Aunque XGBoost presenta métricas muy cercanas, Random Forest demostró una mayor estabilidad en este conjunto de datos particular, permitiendo un balance óptimo entre la precisión de las predicciones y la robustez del sistema frente a valores atípicos de hardware.

---

## 🛠️ Validación en Entorno de Prueba
El sistema incluye una celda de ejecución dinámica al final del notebook que permite validar el modelo con casos aleatorios. Esta prueba de estrés final confirma que el motor de cálculo es capaz de diferenciar correctamente entre segmentos de gama entrada, media y profesional, manteniendo la coherencia con los precios reales observados.

---
**Tecnologías aplicadas**: Python (Pandas, Numpy), Scikit-Learn, XGBoost, Random Forest, GridSearchCV.