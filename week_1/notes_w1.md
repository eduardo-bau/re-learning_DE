# ROW_NUMBER()

Esta función asigna números secuenciales a las filas de un conjunto de resultados, proporcionando un orden claro para su posterior manipulación y análisis. Esto puede hacerse para el conjunto de datos en su totalidad o para distintos grupos de datos dentro del conjunto de datos.

Util para deduplicación, en snowflake existe la función QUALIFY

`ROW_NUMBER() OVER([PARTITION BY value expression, ... ] [ORDER BY order_by_clause])`

```
SELECT Val_1, 
    ROW_NUMBER() OVER(PARTITION BY group_1, ORDER BY number DESC) AS rn
FROM Data;
```

Useful links:
https://duckdb.org/docs/current/sql/functions/dateformat
https://www.datacamp.com/es/tutorial/row-number-sql
https://duckdb.org/docs/2.0/sql/data_types/boolean
https://www.datacamp.com/es/tutorial/coalesce-sql-function
https://www.datacamp.com/es/tutorial/sql-rank

# RANK()

Su principal característica es que asigna la misma posición a los registros empatados y deja saltos en las posiciones posteriores (ranking gaps).

Deduplication: generalmente no es recomendable utilizar RANK() para deduplicar registros cuando necesitas conservar exactamente uno por clave de negocio, ya que múltiples registros podrían recibir la posición 1.

Syntax `RANK() OVER (ORDER BY column)`

# DENSE_RANK()

Asigna una posicion o clasificacion a cada fila dentro de una partición, siguiendo un criterio de ordenamiento



# RESUMEN

ROW_NUMBER() -> Asigna posiciones unicas y consecutivas, incluso ante empates
RANK() -> Comparte posiciones ante empates y deja saltos
DENSE_RANK() -> Comparte posiciones ante empates, sin dejar saltos

RANK(): Los empates comparten rango y, por tanto, quedan huecos tras los empates.

DENSE_RANK(): Los empates comparten rango, pero no hay huecos en la secuencia.

ROW_NUMBER(): Cada fila obtiene un número único sin empates, aunque los valores sean iguales.

Requerimiento	                                                    Función
Conservar exactamente un registro por clave	                        ROW_NUMBER()
Obtener exactamente N registros por grupo, si existen suficientes	ROW_NUMBER()
Clasificar respetando empates y posiciones competitivas	            RANK()
Obtener los N valores distintos más altos	                        DENSE_RANK()
Clasificar respetando empates sin saltos	                        DENSE_RANK()