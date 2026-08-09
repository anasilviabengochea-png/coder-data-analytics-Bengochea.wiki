# Recordatorios de sintaxis SQL

Compilado a partir de los módulos 3, 4 y 5 del curso (DDL/DML/DCL, Consultas SQL, JOINs y UNION).

## Módulo 3 — DDL, DML y DCL

### Crear una tabla
```sql
CREATE TABLE nombre_de_la_tabla (
    nombre_columna_1 tipo_de_dato,
    nombre_columna_2 tipo_de_dato,
    ...
);
```

### Definir una clave primaria (Primary Key)
```sql
CREATE TABLE nombretabla (
    id_columna INT PRIMARY KEY,
    nombrecolumna VARCHAR(50)
);
```

### Definir una clave foránea (Foreign Key)
```sql
CREATE TABLE nombretabla (
    id_columna INT PRIMARY KEY,
    id_columna_relacionada INT,
    FOREIGN KEY (id_columna_relacionada) REFERENCES otratabla(id_columna)
);
```

### Añadir una nueva columna a una tabla
```sql
ALTER TABLE nombretabla
ADD nombrecolumna tipodatocolumna
```

### Borrar una columna de una tabla
```sql
ALTER TABLE nombretabla
DROP COLUMN nombrecolumna
```

### Modificar el tipo de dato de una columna
```sql
ALTER TABLE nombretabla
ALTER COLUMN nombrecolumna tipodatocolumna
```

### Borrar un índice
```sql
DROP INDEX nombretabla.nombreindice
```

### Borrar una tabla
```sql
DROP TABLE nombretabla
```

### Borrar una base de datos
```sql
DROP DATABASE nombrebasededatos
```

### Insertar datos en una tabla
```sql
INSERT INTO nombre_tabla (columna1, columna2)
VALUES (valor1, valor2);
```

### Actualizar datos (siempre con WHERE)
```sql
-- Correcto: actualiza solo la fila indicada
UPDATE nombretabla SET nombrecolumna = valor WHERE id = valor_id;

-- Peligroso: sin WHERE actualiza TODAS las filas
UPDATE nombretabla SET nombrecolumna = valor;
```

### Otorgar y quitar permisos (GRANT / REVOKE)
```sql
-- Conceder permiso de solo lectura sobre una tabla
GRANT SELECT ON nombretabla TO nombreusuario;

-- Quitar ese permiso
REVOKE SELECT ON nombretabla FROM nombreusuario;
```

### Crear un rol y asignar permisos por rol
```sql
-- 1. Crear el rol
CREATE ROLE nombrerol;

-- 2. Asignarle permisos
GRANT SELECT ON nombretabla TO nombrerol;

-- 3. Asignar el rol a una persona
GRANT nombrerol TO nombreusuario;
```

## Módulo 4 — Consultas SQL (SELECT, DISTINCT, GROUP BY)

### Consulta básica
```sql
SELECT columnas_que_quiero
FROM tabla_donde_estan;
```

### Seleccionar valores sin repetir (DISTINCT)
```sql
SELECT DISTINCT columna1, columna2, ...
FROM tabla;
```

### Agrupar resultados (GROUP BY)
```sql
SELECT columna, funcion_agregacion(columna)
FROM tabla
GROUP BY columna;
```

## Módulo 5 — JOINs y UNION

### Estructura general de una consulta con JOIN
```sql
SELECT columnas
FROM tabla1
[JOIN tabla2 ON condición]
WHERE condiciones
ORDER BY columnas;
```

### INNER JOIN (partes de la sintaxis)
```sql
SELECT columnas
FROM tabla1
JOIN tabla2
ON tabla1.campo_comun = tabla2.campo_comun
```

### LEFT JOIN
```sql
SELECT tabla1.columna, tabla2.columna
FROM tabla1
LEFT JOIN tabla2
ON tabla1.campo_comun = tabla2.campo_comun;
```

### UNION (combinar resultados de dos consultas, sin duplicados)
```sql
SELECT columnas
FROM tabla1
UNION
SELECT columnas
FROM tabla2;
```

### UNION ALL (combinar resultados, con duplicados)
```sql
SELECT columnas
FROM tabla1
UNION ALL
SELECT columnas
FROM tabla2;
```

### UNION con tipos de datos distintos (usando CAST)
```sql
SELECT CAST(id AS VARCHAR) AS id_str, nombre FROM tabla1
UNION
SELECT id_str, nombre FROM tabla2;
```

## Módulo 3 (complemento) — Borrado y otras estructuras

### Borrar filas de una tabla (DELETE)
```sql
DELETE FROM nombretabla
WHERE condicion;
```

### Vaciar una tabla completa, sin borrar su estructura (TRUNCATE)
```sql
TRUNCATE TABLE nombretabla;
```

### Crear un índice
```sql
CREATE INDEX nombreindice
ON nombretabla (nombrecolumna);
```

### Crear una vista
```sql
CREATE VIEW nombrevista AS
SELECT columnas
FROM nombretabla
WHERE condicion;
```

## Módulo 4 (complemento) — Filtros y orden

### Filtrar filas (WHERE)
```sql
SELECT columnas
FROM nombretabla
WHERE nombrecolumna operador valor;
-- operadores comunes: =  <>  >  <  >=  <=  BETWEEN  LIKE  IN
```

### Ordenar resultados (ORDER BY)
```sql
SELECT columnas
FROM nombretabla
ORDER BY nombrecolumna ASC | DESC;
```

### Condicional dentro de una consulta (CASE WHEN)
```sql
SELECT columnas,
    CASE
        WHEN condicion1 THEN resultado1
        WHEN condicion2 THEN resultado2
        ELSE resultado_por_defecto
    END AS nombrecolumna_nueva
FROM nombretabla;
```

## Módulo 5 (complemento) — Joins avanzados y consultas anidadas

### RIGHT JOIN
```sql
SELECT tabla1.columna, tabla2.columna
FROM tabla1
RIGHT JOIN tabla2
ON tabla1.campo_comun = tabla2.campo_comun;
```

### FULL OUTER JOIN
```sql
SELECT tabla1.columna, tabla2.columna
FROM tabla1
FULL OUTER JOIN tabla2
ON tabla1.campo_comun = tabla2.campo_comun;
-- Nota: MySQL no soporta FULL OUTER JOIN directamente.
-- Se simula combinando un LEFT JOIN y un RIGHT JOIN con UNION.
```

### Subconsulta (query anidada)
```sql
SELECT columnas
FROM nombretabla
WHERE nombrecolumna IN (
    SELECT nombrecolumna
    FROM otratabla
    WHERE condicion
);
```

### CTE - Common Table Expression (WITH)
```sql
WITH nombre_cte AS (
    SELECT columnas
    FROM nombretabla
    WHERE condicion
)
SELECT columnas
FROM nombre_cte;
```

### Función de ventana (OVER / PARTITION BY)
```sql
SELECT columnas,
    funcion_agregacion(columna) OVER (
        PARTITION BY columna_agrupadora
        ORDER BY columna_orden
    ) AS nombrecolumna_nueva
FROM nombretabla;
```

