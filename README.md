# Análisis de viajes de Zuber en Chicago

Proyecto académico de TripleTen desarrollado con Python y SQL.

## Objetivo
Analizar las empresas de taxis y los principales barrios de destino,
y evaluar si la duración promedio de los viajes desde Loop hasta
el aeropuerto O'Hare cambia los sábados lluviosos.

## Contenido
- Extracción de datos meteorológicos de una página web.
- Consultas SQL con filtros, agrupaciones y uniones.
- Análisis exploratorio y visualización de datos.
- Limpieza de datos y prueba de hipótesis.

## Tecnologías
Python, pandas, Matplotlib, SciPy y SQL.

## Archivo principal
`analisis_zuber.ipynb`

## Datos
El notebook utiliza estos archivos proporcionados por TripleTen:
- project_sql_result_01.csv
- project_sql_result_04.csv
- project_sql_result_07.csv

El código espera encontrarlos en `/datasets/`.
Para ejecutarlo en otro entorno, deben estar disponibles y deben
adaptarse las rutas de lectura si es necesario.

Las consultas SQL están incluidas como texto; requieren acceso
a la base de datos del curso para ejecutarse.

## Principales conclusiones
- Flash Cab lidera el número de viajes analizados.
- Loop, River North y Streeterville destacan como destinos.
- El análisis encuentra una diferencia estadísticamente significativa
  en la duración promedio según las condiciones meteorológicas.
  Esta asociación no demuestra causalidad.
