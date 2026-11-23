Hay que tener en cuenta que no siempre se pueden borrar o modificar datos:

Por ejemplo, si un cliente llama a una empresa pidiendo darse de baja como cliente, pero el cliente tiene algunos pagos pendientes. Si el operador de la BD intenta eliminar el registro `DELETE` el SGBD debería informar de que no es posible eliminar ese registro puesto que hay registros relacionados.

O por ejemplo, se desea cambiar `UPDATE` el nombre de un equipo de la NBA (que es su clave primaria), ¿qué sucede con los jugadores? También habrá que cambiar el nombre del equipo de los jugadores, puesto que el campo Nombre_equipo es una **clave ajena**.

En este punto hay que recordar las cláusulas `REFERENCES` de la sentencia `CREATE TABLE` para crear las relaciones de **clave ajenas-clave primaria** de alguna columna de una tabla:

```sql
REFERENCES nombre_tabla[(nombre_columna,...)]
[ON DELETE CASCADE | SET NULL | NO ACTION]
[ON UPDATE CASCADE | SET NULL | NO ACTION]
```

Las cláusulas `ON DELETE` y `ON UPDATE` personalizan el comportamiento de estos dos casos. Si por ejemplo, se intenta eliminar un registro con otros registros relacionados y se ha seleccionado la opción `ON DELETE NO ACTION` y `ON UPDATE NO ACTION` el comportamiento sería el siguiente:

```sql
CREATE TABLE clientes(
dni VARCHAR(15) PRIMARY KEY,
nombre VARCHAR(50),
direccion VARCHAR(50)
);

CREATE TABLE pagos_pendientes(
dni VARCHAR(15),
IMPORTE double,
FOREIGN KEY(dni) REFERENCES clientes(dni)
ON DELETE NO ACTION
ON UPDATE NO ACTION);

-- Insertamos un cliente y dos pagos pendientes

INSERT INTO clientes VALUES ('5555672L','Pepe Cifuentes','C/Los almendros, 23');

INSERT INTO pagos_pendientes VALUES('5555672L',500), ('5555672L',234.5);

-- Intentamos borrar el cliente y no es posible

DELETE FROM clientes WHERE dni='5555672L';
```
```bash
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails(`empleados`.`pagos_pendientes`, CONSTRAINT`pagos_pendientes_ibfk_1` FOREIGN KEY (`dni`) REFERENCES `clientes`(`dni`) ON DELETE NO ACTION ON UPDATE NO ACTION)
```

Ahora intentamos modificar el dni del cliente y no lo permite

```sql
UPDATE clientes
SET dni='55555555L'
WHERE dni='5555672L';
```

```bash
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails(`empleados`.`pagos_pendientes`, CONSTRAINT `pagos_pendientes_ibfk_1` FOREIGN KEY (`dni`) REFERENCES `clientes`(`dni`) ON DELETE NO ACTION ON UPDATE NO ACTION)
```

De igual modo si se intenta borrar la tabla clientes, tampoco podemos

```sql
DROP TABLE clientes;
```

```bash
ERROR 1217 (23000): Cannot delete or update a parent row: a foreign key constraint fails
```

Sin embargo, si la creación de la relación estuviese personalizada con las opciones `ON UPDATE CASCADE` y `ON DELETE CASCADE`, el comportamiento sería:

```sql
CREATE TABLE clientes(
dni VARCHAR(15) PRIMARY KEY,
nombre VARCHAR(50),
direccion VARCHAR(50)
);

CREATE TABLE pagos_pendientes(
dni VARCHAR(15),
IMPORTE double,
FOREIGN KEY(dni) REFERENCES clientes(dni) ON DELETE CASCADE ON UPDATE CASCADE
);

-- Insertamos un cliente y dos pagos pendientes

INSERT INTO clientes VALUES ('5555672L','Pepe Cifuentes','C/Los almendros, 23');

INSERT INTO pagos_pendientes VALUES('5555672L',500),('5555672L',234.5);

-- Intentamos borrar el cliente

DELETE FROM clientes WHERE dni='5555672L';
```

```bash
Query OK, 1 row affected (0.00 sec)
```

Además se verificamos que ha borrado en cascada sus pagos pendientes

```sql
SELECT *
FROM clientes;
```

```bash
Empty set (0.01 sec)
```

Si en lugar de borrar el cliente se hubiera cambiado el dni

```sql
UPDATE clientes
SET dni='55555555L'
WHERE dni='5555672L';
```

```bash
Query OK, 1 row affected (0.09 sec) Rows matched: 1 Changed: 1 Warnings: 0
```

Comprobamos que ha cambiado el dni de los pagos en cascada

```sql
SELECT *
FROM pagos_pendientes;
```

```bash
+-----------+---------+
| dni		| IMPORTE |
+-----------+---------+
| 55555555L |     500 |
| 55555555L |   234.5 |
+-----------+---------+
2 rows in set (0.01 sec)
```