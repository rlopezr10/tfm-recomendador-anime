# Sistema de recomendación híbrido de anime con Spark a partir de datos de MyAnimeList

Trabajo Fin de Máster del **Máster en Big Data (online)** de IMF Smart Education.

- **Autor:** Raúl López Rodríguez
- **Tutor:** Juan Manuel Moreno Lamparero
- **Fecha:** diciembre de 2026

## Descripción

Sistema de recomendación de anime construido con Apache Spark sobre más de 109 millones de registros de usuarios de MyAnimeList. Compara cuatro modelos:

1. **Popularidad:** recomienda a todos los usuarios los animes mejor valorados por más usuarios. Es el modelo de referencia.
2. **Filtrado colaborativo:** ALS de Spark MLlib.
3. **Basado en contenido:** similitud coseno entre las características de los animes (géneros, estudios, tipo, origen, año y episodios).
4. **Híbrido:** combinación ponderada de los tres anteriores.

## Datos

[Anime Recommendation Database 2020](https://www.kaggle.com/datasets/hernan4444/anime-recommendation-database-2020) (Hernan4444, 2020), publicado en Kaggle. Los datos no se incluyen en este repositorio por su tamaño. Los notebooks se ejecutaron en Kaggle con el conjunto de datos añadido como entrada.

## Notebooks

Los notebooks deben ejecutarse en este orden. Cada uno usa como entrada la salida del anterior.

| Notebook | Contenido |
|---|---|
| `tfm-1-carga-datos.ipynb` | Carga de los CSV, conversión a Parquet, control de calidad, limpieza del catálogo y de las interacciones, filtrado y muestra representativa |
| `tfm-2-analisis-datos.ipynb` | Análisis exploratorio con Spark SQL: catálogo, valoraciones, popularidad, usuarios y abandono. Exporta las figuras y las tablas para Power BI |
| `tfm-3a-recomendaci-n1-pop-y-als.ipynb` | Partición de los datos, métricas, modelo de popularidad, prueba de viabilidad con el conjunto completo, validación cruzada y modelo ALS final |
| `tfm-3b-recomendaci-n2-contenido-e-h-brido.ipynb` | Modelo de contenido, modelo híbrido con ajuste de pesos, evaluación comparativa, arranque en frío y animes similares |

## Entorno

- Notebooks de Kaggle: 4 núcleos y 31 GB de RAM
- Python 3, PySpark 4.0.4 (modo local) y OpenJDK 21
- pandas, numpy, SciPy, scikit-learn y matplotlib
- Power BI Desktop para el cuadro de mando (el fichero `.pbix` se entrega junto con la memoria)

## Resultados principales

Resultados sobre 20.000 usuarios de evaluación. Se considera relevante un anime valorado con un 8 o más.

| Modelo | Precision@10 | Recall@10 | Tasa de acierto | Cobertura |
|---|---|---|---|---|
| Popularidad | 0,154 | 0,089 | 67,8 % | 0,67 % |
| ALS | 0,086 | 0,048 | 48,5 % | 16,87 % |
| Contenido | 0,018 | 0,012 | 14,5 % | 77,27 % |
| **Híbrido** | **0,194** | **0,115** | **75,4 %** | **2,46 %** |

El modelo híbrido mejora en un 27 % la Precision@10 del modelo de popularidad y recomienda 3,7 veces más animes distintos. En el escenario de arranque en frío (300 animes sin valoraciones), el modelo de contenido acierta 2,8 veces más que una recomendación aleatoria.

## Reproducibilidad

Todos los procesos aleatorios (muestras, particiones y selección de usuarios) usan la semilla 42.
