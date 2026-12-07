# Análisis de clientes ConnectaTel

Análisis exploratorio, limpieza y segmentación de clientes de ConnectaTel, una empresa de telecomunicaciones que ofrece planes Básico y Premium. El objetivo es construir un perfil estadístico de los clientes, detectar comportamientos atípicos, crear segmentos y sugerir mejoras en la oferta de planes.

[![Open In Colab](

## Datasets

- **plans.csv**: planes actuales (precio, minutos, mensajes y GB incluidos, costo por extra).
- **users_latam.csv**: clientes con edad, ciudad, fecha de registro, plan y fecha de cancelación (`churn_date`).
- **usage.csv**: registros de uso real (llamadas y mensajes), con duración, longitud y fecha.

## Etapas del análisis

1. **Carga y exploración**: lectura de los tres datasets, revisión de dimensiones, tipos de datos y valores nulos.
2. **Identificación de problemas de calidad**: valores sentinel (`-999` en edad, `"?"` en ciudad), fechas fuera de rango en `reg_date` y análisis de valores faltantes.
3. **Limpieza**: reemplazo de sentinels, conversión a fechas y tratamiento de nulos. Los nulos de `duration` y `length` se clasificaron como MAR (dependen de `type`) y se dejaron como nulos.
4. **Agregación por usuario**: resumen de mensajes, llamadas y minutos por `user_id`, combinado con el perfil de usuarios.
5. **Análisis estadístico y visual**: resúmenes con `describe()`, histogramas por plan y boxplots para detectar outliers con el método IQR.
6. **Segmentación**: grupos de uso (Bajo, Medio y Alto uso) según llamadas y mensajes, y grupos de edad (Joven, Adulto y Adulto Mayor).
7. **Conclusiones**: hallazgos y recomendaciones para la oferta de planes.

## Principales hallazgos

- **Calidad de datos**: 1 sentinel en edad, 96 valores `"?"` en ciudad y 40 fechas de 2026 en `reg_date`, imposibles con datos hasta 2024. Los nulos de `churn_date` (≈88%) son esperados, porque indican usuarios activos.
- **Segmentos por uso**: Uso medio ≈74%, Bajo uso ≈20%, Alto uso ≈7%. 
- **Segmentos por edad**: Adulto ≈50%, Adulto Mayor ≈31%, Joven ≈19%. 
- **Outliers**: se mantienen. Son poco frecuentes (menos del 3%) y parecen valores reales de alto consumo.

## Cómo ejecutar el notebook

**Opción 1: Google Colab (recomendada)**
1. Haz clic en el badge de arriba.
2. Sube los CSV al entorno o ajusta las rutas en la celda de carga.
3. Ejecuta **Entorno de ejecución → Ejecutar todas**.

**Opción 2: local**
1. Clona el repositorio: `git clone https://github.com/felipedata07/analysis_everpeak.git`
2. Instala las dependencias: `pip install pandas numpy seaborn matplotlib jupyter`
3. Abre el notebook con `jupyter notebook` y ejecuta todas las celdas en orden.

## Requisitos

- Python 3.9 o superior
- pandas, numpy, seaborn, matplotlib
