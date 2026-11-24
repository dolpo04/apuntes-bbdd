[Documentación oficial MariaDB](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/changing-deleting-data/update#cte-syntax)

[Documentación oficial MySQL](https://dev.mysql.com/doc/refman/9.7/en/update.html)

**SINTAXIS**

```sql
UPDATE nombre_tabla
SET col-1=valor [,col-2=valor, ...]
WHERE condición;
```

`UPDATE` permite modificar los valores de una o más filas escogidas de una tabla, después de actualizar registros utilizando una consulta de actualización, no puede deshacer la operación.

**Ejemplos**

```sql
UPDATE centro
SET 
pobcen = 'Cehegín',
dircen = 'C/ Espartero 56'
WHERE codcen = 'OFZS';
```

*Cambia la dirección y población del centro con código OFZS.*

Se pueden utilizar expresiones aritméticas en la sentencia `SET` para calcular nuevos valores de columna basándose en los actuales. Si no utilizamos la cláusula `WHERE` los cambios se harán en todos los registros.

```sql
UPDATE departamento
SET 
preanu = preanu * 1.05;
```

*Incrementa el presupuesto anual de todos los departamentos en un 5%.*

Se pueden utilizar un `SELECT`  en la cláusula `WHERE` para que se hagan modificaciones masivas que cumplan los requerimientos del `SELECT`.

```sql
UPDATE departamento
SET 
preanu=preanu + 1000000
WHERE codcen=(SELECT codcen FROM centro WHERE nomcen LIKE 'Prod%');
```

*Incrementa el presupuesto anual de los departamentos cuyo nombre empieza por la cadena 'Prod' en 1000000.*
