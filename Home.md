# Proyecto de Inteligencia Artificial: Análisis de Películas y Votaciones con Software Libre

## 1.Introducción

El presente proyecto tiene como objetivo aplicar técnicas de análisis de datos e inteligencia artificial utilizando exclusivamente herramientas y librerías de software libre. Se trabajó en la plataforma Google Colab para desarrollar un entorno colaborativo y basado en la nube.
El análisis se basa en dos conjuntos de datos: uno obtenido desde un archivo CSV con información de películas (IMDb Top 1000) y otro desde una base de datos SQLite que simula votaciones de usuarios. A través del uso de Pandas, Matplotlib, y SQLite, se integraron, analizaron y visualizaron los datos con el propósito de extraer conclusiones útiles que podrían utilizarse para recomendar películas o detectar tendencias de preferencia.
## 2.Marco teórico 
### Pandas
Pandas es una biblioteca de código abierto para Python que facilita la manipulación y análisis de datos estructurados. Proporciona estructuras de datos eficientes, como las Series y los DataFrames, que permiten realizar operaciones complejas de forma sencilla y rápida. Pandas es especialmente útil para trabajar con datos tabulares, como los que se encuentran en archivos CSV o bases de datos SQL. Su integración con otras bibliotecas de Python y su capacidad para manejar grandes volúmenes de datos la convierten en una herramienta esencial en el análisis de datos y la ciencia de datos.
### SQLite
SQLite es un motor de base de datos relacional ligero y autónomo que no requiere de un servidor para funcionar. Es ideal para aplicaciones locales o de tamaño medio, ya que permite almacenar y consultar datos utilizando el lenguaje SQL sin necesidad de configuraciones complejas. Su naturaleza embebida y su facilidad de uso lo hacen adecuado para proyectos que requieren una base de datos sencilla y eficiente.
### Matplotlib 
Matplotlib es una biblioteca de Python para la creación de gráficos y visualizaciones. Permite generar desde simples gráficos de líneas hasta complejas visualizaciones interactivas, siendo ampliamente utilizada en la comunidad científica y de análisis de datos. Matplotlib proporciona una interfaz similar a MATLAB, lo que facilita su adopción por parte de usuarios familiarizados con ese entorno.
### Google Colab
Google Colab es una plataforma gratuita basada en la nube que permite escribir y ejecutar código en Python a través de notebooks. Facilita la colaboración en tiempo real y proporciona acceso a recursos computacionales como GPUs, sin necesidad de configuración local. Colab es especialmente útil para proyectos de aprendizaje automático, análisis de datos y educación, ya que permite compartir y ejecutar código de forma sencilla y eficiente.

## 3. Descripción de los Datasets Usados
Dataset 1: IMDb Top 1000 Movies

* Formato: CSV (IMDb_Top_1000.csv)
* Origen: Kaggle (descargado previamente)
* Descripción: Contiene información de las 1000 películas mejor valoradas en IMDb según la comunidad, incluyendo metadatos relevantes para análisis de rendimiento, recepción y características del contenido.

![image](https://github.com/user-attachments/assets/39dec0ab-f9c0-486a-9a21-7cbc0363053b)

Dataset 2: Votaciones de Usuarios (Base de Datos SQLite)

* Formato: .db (SQLite)
* Archivo: votaciones.db
* Tabla principal: votaciones
* Descripción: Este dataset fue generado con fines académicos y representa las calificaciones que distintos usuarios dieron a una selección de películas presentes en el dataset de IMDb.
Estructura de la tabla:

![image](https://github.com/user-attachments/assets/4ccf3056-29fb-4a85-adc1-a8956a5c263d)

El propósito de combinar ambos conjuntos de datos fue analizar de manera más profunda cómo se relacionan las valoraciones obtenidas en IMDb con las calificaciones asignadas por usuarios locales en la base de datos creada. Esta integración permitió identificar qué películas gozan de una mejor recepción tanto a nivel global como en un contexto más personalizado, evaluar posibles correlaciones entre métricas clave como los ingresos generados (Revenue), la calificación promedio (Rating) y las puntuaciones otorgadas por los usuarios. Además, se exploró qué géneros cinematográficos o directores tienden a concentrar las mejores evaluaciones, lo que ofrece información valiosa para comprender preferencias comunes y tendencias dentro del cine de alta valoración.
## 4.Descripción de los pasos realizados
El desarrollo del proyecto comenzó con la selección de Google Colab como plataforma colaborativa, aprovechando su compatibilidad con Python, Pandas, SQLite y bibliotecas de visualización como Matplotlib y Seaborn. Inicialmente, se importaron las librerías necesarias para el tratamiento de datos, conexión con la base de datos, análisis estadístico y creación de gráficas.
Posteriormente, se cargó el primer dataset (IMDb_Top_1000.csv) utilizando pandas.read_csv, lo cual permitió inspeccionar su estructura y realizar una limpieza básica de datos. Se identificaron valores nulos en columnas como Revenue (Millions) y Metascore, los cuales fueron tratados mediante eliminación o imputación según el análisis. También se normalizaron campos como Genre, que contenían múltiples géneros separados por comas, para permitir una clasificación más precisa.

![image](https://github.com/user-attachments/assets/ef291a59-1d6c-4e71-bcd6-3c0eb3a56cfd)

En paralelo, se generó una base de datos en formato SQLite llamada votaciones.db, la cual contiene una tabla con votaciones de usuarios locales. Esta tabla fue cargada desde un archivo .sql o directamente creada con código Python mediante sqlite3. Usando consultas SQL y pandas.read_sql_query, se extrajo la información necesaria para cruzarla con el dataset principal, emparejando las películas por título (movie_title vs. Title).
![image](https://github.com/user-attachments/assets/a6084bd8-4b2d-41bf-806a-6b29d91c2549)

El análisis de datos incluyó operaciones de agrupamiento (groupby) para calcular promedios de calificaciones por película, género y director. Se calcularon estadísticas descriptivas como medias, medianas y desviaciones estándar para los campos Rating, Revenue (Millions) y calificacion (de la base de datos). Además, se crearon nuevas columnas para facilitar el análisis, como Decada (a partir del año de estreno) y Genero_Principal, extrayendo solo el primer género listado por película.
Para la visualización de datos, se emplearon las bibliotecas Matplotlib y Seaborn, que permitieron representar gráficamente los hallazgos. Se generaron gráficos de barras para mostrar las películas mejor valoradas por los usuarios locales, histogramas para analizar la distribución de la duración de las películas, diagramas de caja (boxplots) para comparar ingresos según el género, y gráficos de dispersión que muestran la relación entre la calificación de IMDb y el Metascore de la crítica especializada. También se creó un gráfico de correlación tipo heatmap que revela la relación entre variables numéricas como Votes, Rating, Revenue y Metascore.
### Descripción de las visualizaciones generadas
Durante el análisis, se generaron varias visualizaciones que permitieron interpretar de forma gráfica los patrones encontrados en los datos:
•	Top 10 películas según calificación de usuarios: Se utilizó un gráfico de barras horizontales (barh) para mostrar las 10 películas mejor valoradas por los usuarios locales registrados en la base de datos. El promedio de calificación por título fue calculado mediante un groupby, y las barras se ordenaron en forma descendente para facilitar la lectura visual.

![image](https://github.com/user-attachments/assets/f8eaa85d-3a16-4afd-91d4-f14deb2aed69)
![image](https://github.com/user-attachments/assets/7ee6fc9b-b518-44fc-8907-887b5b077ecd)

•	Relación entre calificaciones de usuarios y ratings de IMDb: Se creó un diagrama de dispersión utilizando seaborn.scatterplot, el cual permite observar si existe alguna correlación entre la calificación local de los usuarios y el rating global de IMDb. Los datos fueron coloreados según el identificador de usuario (usuario_id) para visualizar patrones entre distintas personas.
![image](https://github.com/user-attachments/assets/288cd786-0088-472c-85f3-4d2d1eedbb69)
![image](https://github.com/user-attachments/assets/dd4f0df4-65a4-4959-b918-59beb26cd7db)

•	Distribución de películas por género principal: Para visualizar la popularidad de los géneros, se extrajo el primer género listado de cada película usando str.split() y se contó su frecuencia con value_counts(). Luego, se construyó un gráfico de barras verticales con los 10 géneros más comunes, lo que permitió observar cuáles son los más representados dentro del top 1000 de IMDb.
![image](https://github.com/user-attachments/assets/9966f428-cf98-4cac-85c6-8841e3e19a57)
![image](https://github.com/user-attachments/assets/14ca5062-917e-480a-9a6c-98942317c587)

## 5.Conclusiones
Este proyecto permitió ver cómo, usando herramientas gratuitas como Pandas, SQLite, Matplotlib y Google Colab, se puede crear una aplicación de inteligencia artificial que analiza datos de forma práctica y en equipo. Al juntar información de un archivo CSV con otra que estaba en una base de datos, logramos hacer un análisis más completo sobre películas, incluyendo las opiniones reales de algunos usuarios.
Pudimos ver que, en algunos casos, las calificaciones que dan los usuarios coinciden con las que aparecen en IMDb, pero en otros no, lo que demuestra que cada persona o grupo puede tener gustos diferentes. También descubrimos que los géneros más comunes entre las películas más valoradas son el drama y la acción, y que algunos directores suelen hacer películas que reciben buenas calificaciones.
Este proyecto mostró que con las herramientas adecuadas se puede trabajar con datos de diferentes fuentes, analizarlos y presentarlos de manera clara con gráficos. Además, abre la posibilidad de seguir mejorando, por ejemplo, creando un sistema que recomiende películas o haciendo una página web para que otros puedan ver y usar este análisis.



## 6. Bibliografía

•	Pandas: https://pandas.pydata.org/

•	SQLite: https://www.sqlite.org/

•	Matplotlib: https://matplotlib.org/

•	Google Colab: https://colab.research.google.com/


