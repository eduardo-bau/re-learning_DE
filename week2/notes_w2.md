# NTILE()

distribuye registros ordenados de una partición en un numero determinado de grupos (buckets) de tamaño aproximadamente igual

Su objetivo es segmentar una población de grupos

Sintaxis:
```
NTILE(n) OVER (
    PARTITION BY column1
    ORDER BY column2 DESC
) AS bucket
```

Ejemplo:
```
WITH customer_segments AS (
    SELECT
        customer_id,
        balance,
        NTILE(4) OVER (
            ORDER BY balance DESC, customer_id
        ) AS bucket
    FROM customers
)
SELECT
    customer_id,
    balance,
    CASE bucket
        WHEN 1 THEN 'Premium'
        WHEN 2 THEN 'Gold'
        WHEN 3 THEN 'Silver'
        WHEN 4 THEN 'Standard'
    END AS customer_segment
FROM customer_segments;
```

Ten en cuenta que los registros se van llenando los primeros grupos se llevan al mayor cantidad de registros, y los ultimos la menor, como si fuera una distribución

Ejemplo quiere 5 grupos de una base de 17 registros

q = 17 / 5 = 3.4

r = 17 mod 5 = 2

q + 1 -> esto siempre llevara los registros

r es la cantidad de registros que me quedan sobrantes

Por lo tanto los primeros dos grupos llevaran 4 registros, mientras que los ultimos 3 llevaran 3

4,4,3,3,3