# analysis-everpeak
# Proyecto Sprint 5 -Data Analyst - TripleTen

Análisis  que cruza indicadores de congestión vehicular con indicadores económicos de 15 ciudades de 7 países, para identificar en qué ciudades podría tener mayor impacto una inversión en transporte.

## Datos

- **TomTom Traffic Index**: registros de congestión por ciudad (`tomtom_traffic.csv`). Cubren solo de octubre de 2024 a enero de 2025, por lo que el "año 2024" es un periodo parcial.
- **OECD Cities**: PIB per cápita, desempleo, PM2.5 y población por ciudad (`oecd_city_economy.csv`), para 2023 y 2024.

## Flujo del análisis

1. Carga y exploración de ambos datasets.
2. Limpieza: conversión de fechas y de valores numéricos con formato europeo, y estandarización de nombres de columnas.
3. Filtro de registros de 2024 y promedios de tráfico por ciudad.
4. Unión tipo `INNER JOIN` por `city` y `year`.
5. Visualizaciones: distribución del retraso por congestión, distribución del PIB per cápita y comparación por ciudad.
6. Exportación del dataset final.

## Resultados principales

- Ciudad de México tiene el mayor retraso acumulado por congestión en el periodo analizado.
- No se observa una relación clara entre PIB per cápita y congestión.

## Limitaciones

- Los datos de tráfico no cubren el año completo.
- Los resultados son orientativos y no establecen causalidad.
- El valor de PIB per cápita de Santiago en 2024 debe validarse con la fuente.

## Uso

1. Colocar los archivos CSV en la carpeta `datasets/` (o ajusta las rutas en el notebook).
2. Ejecuta `ladb_mobility_economy_project.ipynb`.
3. El resultado se guarda en `ladb_mobility_economy_2024_clean.csv`.
