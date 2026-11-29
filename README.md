# analysis-everpeak

# Contenido del repositorio

Este es un análisis para el proyecto del sprint 5 del bootcamp  que cruza indicadores de congestión vehicular con indicadores económicos de 15 ciudades de 7 países, para identificar en qué ciudades podría tener mayor impacto una inversión en transporte.


## Flujo del análisis

1. Carga y exploración de ambos datasets.
2. Limpieza: conversión de fechas y de valores numéricos con formato europeo, y estandarización de nombres de columnas.
3. Filtro de registros de 2024 y promedios de tráfico por ciudad.
4. Unión tipo `INNER JOIN` por `city` y `year`.
5. Visualizaciones: distribución del retraso por congestión, distribución del PIB per cápita y comparación por ciudad.
6. Exportación del dataset final.



## Conclusiones

- Los datos de tráfico no cubren el año completo.
- Los resultados son orientativos y no establecen causalidad.
- El valor de PIB per cápita de Santiago en 2024 debe validarse con la fuente.

## ¿Cómo reproducir

1. Colocar los archivos CSV en la carpeta `datasets/` (o ajusta las rutas en el notebook).
2. Ejecuta `ladb_mobility_economy_project.ipynb`.
3. El resultado se guarda en `ladb_mobility_economy_2024_clean.csv`.
