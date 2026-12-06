# Análisis y Predicción de Ventas — Inteligencia Comercial (Vanish y Lysol)

Proyecto final de la profesión **Científico de Datos (EBAC)**. Este análisis integra limpieza de datos, exploración visual, segmentación de productos, consultas SQL, visualización ejecutiva en Power BI y modelos de pronóstico de series de tiempo para apoyar la toma de decisiones comerciales y de inventario.

## Objetivo
Evaluar el desempeño histórico de ventas en categorías de cuidado del hogar y generar pronósticos confiables a 12 semanas para marcas estratégicas (**Vanish** y **Lysol**).

## Herramientas Utilizadas
* **Python:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn, Statsmodels.
* **Bases de Datos:** SQLite (SQL).
* **Business Intelligence:** Power BI.
* **Machine Learning:** Clustering (K-Means) y Series de Tiempo (ARIMA).

## Flujo del Proyecto y Resultados Clave

### 1. Ingeniería y Limpieza de Datos (Python)
* Consolidación de 5 tablas originales (`FACT_SALES`, `DIM_CALENDAR`, `DIM_PRODUCT`, `DIM_CATEGORY`, `DIM_SEGMENT`) en una base limpia de **122,002 registros** y **22 columnas** (80 semanas: 2022–2023) con **0 valores nulos** en campos clave.

### 2. Análisis Exploratorio (EDA) y SQL
* **Ventas totales:** $11.04M MXN (391.76 mil unidades).
* **Región líder:** *Total Autos Scanning México* concentra el **50%** del valor total ($5.52M).
* **Top 5 Marcas (SQL):** Cloralex ($5.39M), Vanish ($2.17M), Clorox ($1.37M), Blancatel ($652k) y Oxi Clean ($437k).

### 3. Segmentación de Productos (K-Means)
* El método del codo determinó **K = 3** como número óptimo de clústeres:
  * **Clúster 1 (Productos estrella):** 3 ítems con ventas promedio de $981,556 y alta rotación (88.28 u/sem).
  * **Clúster 2 (Desempeño sólido):** 28 ítems con ventas promedio de $116,876 (43.42 u/sem).
  * **Clúster 0 (Base de baja rotación):** 319 ítems con oportunidad de optimización comercial (4.52 u/sem).

### 4. Pronóstico de Demanda (ARIMA — Validación 80/20)
* **Vanish — `ARIMA(2, 1, 1)`:** MAPE de **9.36%** (RMSE: $4,315.51 | MAE: $3,070.78). Proyección a 3 meses: **$373,459** (~$31,122/semana).
* **Lysol — `ARIMA(0, 1, 1)`:** MAPE de **15.19%** (RMSE: $112.63 | MAE: $99.41). Proyección a 3 meses: **$8,181** (~$682/semana).

## Conclusiones y Recomendaciones
* **Abasto en Vanish:** Sostener inventario estable para cubrir una demanda proyectada de ~$31k semanales.
* **Control de stock en Lysol:** Ajustar pedidos para evitar sobrestock ante un volumen más bajo y estable.
* **Impulso al Clúster 0:** Diseñar promociones focalizadas o depuración de catálogo para los 319 productos de baja rotación.
* **Siguientes pasos:** Evolucionar hacia modelos **SARIMAX** incorporando precios, descuentos y estacionalidad anual.

## Archivos del Repositorio
* `Analisis_Ventas_M58_Hugo_Zuniga.ipynb` — Notebook completo con código, visualizaciones y validaciones.
* `Proyecto_Final_M58_Hugo_Zuniga.pptx` — Presentación ejecutiva de resultados.
* `Dashboard_Ventas_M58_Hugo_Zuniga.pbix` — Tablero interactivo en Power BI. analisis-prediccion-ventas-reckitt
Análisis de ventas, segmentación K-Means y pronóstico ARIMA con Python, SQL y Power BI
