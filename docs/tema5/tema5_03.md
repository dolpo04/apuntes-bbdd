[Documentación oficial MariaDB](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/changing-deleting-data/delete)

[Documentación oficial MySQL](https://dev.mysql.com/doc/refman/9.7/en/delete.html)

## DELETE

**SINTAXIS**

```sql
DELETE FROM nombre_tabla
[WHERE condición];
```

`DELETE` borra todas las filas de una tabla, pero no la tabla. La cláusula `WHERE` selecciona las filas a borrar, si no se utiliza dicha cláusula se borran todos los registros de la tabla.

Borrar los registros de la tabla clientes cuya ciudad sea Vigo.

```sql
DELETE FROM clientes
WHERE localidad = "Vigo";
```

## TRUNCATE

**SINTAXIS**

```sql
TRUNCATE TABLE nombre_tabla;
```

`TRUNCATE` borra todas las filas de una tabla. A diferencia de `DELETE`, reinicia los campos autonuméricos (si los hay) para que vuelvan a empezar por el valor 1. Con `DELETE` los campos autonuméricos continuarían desde el último valor asignado. 

**Ejemplo:**

```sql
TRUNCATE TABLE clientes;
```