1. La Sentencia SELECT y el uso de *
La estructura básica de una consulta es:

sql

**SELECT columnas_que_quiero**
**FROM tabla_donde_estan;**

Si realmente necesitas ver cada rincón de una tabla, usamos el asterisco (*):

sql

SELECT * FROM tabla_1;

Interpretación: "Selecciona todas las columnas de la tabla_1".

2. Selección de columnas específicas

Listar las columnas separadas por comas, hace que tu consulta sea más rápida y fácil de leer.

sql


SELECT columna_1, columna_2 FROM tabla_1;

3. Alias de Columnas
Te permiten renombrar temporalmente estas columnas en el resultado de tu consulta para que sean amigables para el usuario final.

Usamos la palabra clave AS:

sql

SELECT product_name AS producto, price AS precio_unitario FROM inventario;

¿Por qué usar Alias?

Claridad: total_gross_revenue se entiende mejor como ingresos_totales.

Preparación para Reportes: Si vas a enviar estos datos a Power BI o Excel, los alias ya dejan los encabezados listos para una presentación profesional.

Cálculos: (Lo verás más adelante) pero los alias son vitales para dar nombre a resultados de sumas o promedios.

Errores comunes a evitar

Olvidar la coma: Escribir SELECT nombre apellido FROM tabla causará un error. SQL pensará que apellido es un alias de nombre o simplemente se confundirá. Debe ser nombre, apellido.

Comas al final: No pongas una coma después de la última columna antes del FROM. SELECT col1, col2, FROM tabla es un error de sintaxis frecuente.

Alias con espacios: Si quieres que tu alias tenga espacios (ej. Precio Final), debes usar comillas dobles: AS "Precio Final". Sin embargo, la mejor práctica en datos es usar guiones bajos: AS precio_final.