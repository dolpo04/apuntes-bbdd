[Documentación oficial MariaDB](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/inserting-loading-data/insert)

[Documentación oficial MySQL](https://dev.mysql.com/doc/refman/9.7/en/insert.html)

## Añadir una fila a una tabla ya existente.

```sql
INSERT INTO nombre_tabla (col-1, col-2, …)
VALUES (val-1, val-2,…);
```

Los valores deben coincidir con las columnas en los siguiente valores:

- Deben ser del mismo tipo de datos.

- Deben entrar en los límites del tamaño de las columnas.

- Debe haber un correspondencia posicional uno a uno entre los valores y la columna.

**Ejemplo:**

```sql
INSERT INTO habilidad (CodHab, DesHab)
VALUES ('INFOR','Informática');
```

*Inserta una nueva habilidad en la tabla.*

Si no se especifica la lista de campos, la lista de valores debe seguir el orden de las columnas según fueron creados (es el orden de columnas según las devuelve el comando **DESCRIBE**).

```sql
INSERT INTO habilidad VALUES ('BBDD', 'Bases de Datos');
```

**Ejemplo:**

Vamos a crear una tabla llamada clientes en la base de datos empleados, con los siguientes campos <span class="subrayado">**dni**</span>, **nombre**, **apellido1**, **apellido2**, **localidad**, **dirección** y cuya localidad tiene como valor por defecto Ourense. Veamos las siguientes instrucciones.

```sql
INSERT INTO clientes
VALUES('11111111','Pedro','Gutiérrez', 'Crespo',DEFAULT,NULL);

INSERT INTO clientes(dni,nombre,apellido1,apellido2)
VALUES('11111111','Pedro','Gutiérrez', 'Crespo');
```

*¿son equivalentes?*

La palabra `DEFAULT` fuerza a utilizar el valor por defecto al campo, mientras que NULL le asigna dicho valor al ese campo.

## Añadir múltiples filas a una tabla ya existente

```sql
INSERT INTO nombre_tabla (col-1, col-2, …)
VALUES (val-1, val-2,…),
(…,…,…,…),
(…,…,…,…),
...;
```

**Ejemplo:**

```sql
INSERT INTO clientes
VALUES( '11111111','Pedro','Gutiérrez', 'Crespo',DEFAULT,NULL),
('22222222','Pablo','García','Martínez',DEFAULT,'C/ASTURIAL 25'),
('33333333','Ana','López','Sánchez','Elche','Avda. Constitución 1');
```

## Añadir filas con la sentencia SET

```sql
INSERT INTO nombre_table SET col = valor [{,col = valor}];
```

**Ejemplo:**

```sql
INSERT INTO clientes SET
dni = '44444444',
nombre = 'Cristina',
apellido1 = 'Canales',
apellido2 = 'Martinez',
localidad = 'Vigo',
direccion = 'C/Naranjos 50';
```
