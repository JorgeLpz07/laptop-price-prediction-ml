# 📈 Reporte de Análisis: Predicción de Precios en el Mercado de Laptops

Este proyecto documenta el desarrollo y validación de una solución analítica para la estimación de precios de equipos portátiles. El objetivo central fue evaluar la viabilidad de un motor de cálculo que automatice la valoración de activos basándose en sus especificaciones técnicas de hardware.

---

## 🔍 Resumen de Hallazgos

El análisis concluye que es posible modelar el comportamiento de precios con una confianza del **84% (R² Score)** utilizando arquitecturas de gradiente aumentado (XGBoost). Tras la fase de preprocesamiento de datos y limpieza de componentes, se determinó que el error promedio del sistema se sitúa en los **$159 USD**.

### Indicadores de Desempeño Final (XGBoost):
- **Explicación de Varianza (R²)**: 0.8430
- **Error Medio Absoluto (MAE)**: $159.32 USD

---

## 📊 Comparativa de Modelos Evaluados

Se realizó un benchmark comparativo bajo condiciones de validación cruzada para asegurar la reproducibilidad de los resultados:

| Modelo Evaluado | MAE Promedio (USD) | R² Score |
| :--- | :--- | :--- |
| **XGBoost (Optimizado)** | **$159.32** | **0.8430** |
| Random Forest | $160.62 | 0.8353 |
| Árbol de Decisión | $197.55 | 0.6719 |
| Regresión Lineal | $238.97 | 0.7045 |

---

## 💡 Conclusión y Selección Técnica

Tras la comparativa técnica, se ha seleccionado **XGBoost** como el mejor modelo. La justificación técnica se basa en su excelente capacidad para capturar patrones complejos en los datos de hardware y su eficiencia computacional.

Aunque otros modelos presentan métricas similares, XGBoost ofrece una arquitectura robusta para la estimación de precios, permitiendo un balance óptimo entre la precisión de las predicciones y la escalabilidad del sistema para futuras actualizaciones del dataset.

---

## 🛠️ Validación en Entorno de Prueba
El sistema incluye una celda de ejecución dinámica al final del notebook que permite validar el modelo con casos aleatorios. Esta prueba de estrés final confirma que el motor de cálculo es capaz de diferenciar correctamente entre segmentos de gama entrada, media y profesional, manteniendo la coherencia con los precios reales observados.

---
**Tecnologías aplicadas**: Python (Pandas, Numpy), Scikit-Learn, XGBoost, GridSearchCV.