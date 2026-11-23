Podemos hacer inserciones masivas utilizando `SELECT`, es decir, seleccionando datos o registros de otras tablas.

**SINTAXIS**

```sql
INSERT INTO table(column1, column2, ... )
SELECT colname1, colname2, …
FROM tablename1, tablename2
[WHERE conditions];
```

**Ejemplos**

```sql
INSERT INTO empleados_jubilados
SELECT *
FROM empleado
WHERE DATE_ADD(fecnaemp,INTERVAL 65 YEAR)<=CURDATE();
```

*Esta sentencia añadiría a la tabla empleados_jubilados los empleados que a fecha de hoy tienen 65 o más años.*

La tabla empleados_jubilados también se podría haber creado directamente con los datos:

```sql
CREATE TABLE empleados_jubilados
SELECT *
FROM empleado
WHERE DATE_ADD(fecnaemp,INTERVAL 65 YEAR)<=CURDATE();
```
