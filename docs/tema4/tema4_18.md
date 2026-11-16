
Los índices son objetos que forman parte del esquema que hacen que las bases de datos aceleren las operaciones de consulta y ordenación sobre los campos a los que el índice hace referencia.

Se almacenan aparte de la tabla a la que hace referencia, lo que permite crearlos y borrarlos en cualquier momento.

Lo que realizan es una lista ordenada por la que el SGBD puede acceder para facilitar la búsqueda de los datos. Cada vez que se añade un nuevo registro, los índices involucrados se actualizan a fin de que su información esté al día. De ahí que cuantos más índices haya, más le cuesta al sistema gestor añadir registros, pero más rápidas se realizan las instrucciones de consulta.

La mayoría de los índices se crean de manera implícita, como consecuencia de las restricciones **PRIMARY KEY, UNIQUE y FOREIGN KEY**. Estos son índices obligatorios, porque los crea el propio SGBD.

Aparte de los índices obligatorios comentados anteriormente, se pueden crear índices de forma explícita para aquellos campos sobre los cuales se realizarán búsquedas e instrucciones de ordenación frecuente.

## Sintaxis

```sql
CREATE [UNIQUE] INDEX indice ON tabla (campo [ASC|DESC], campo1 [ASC|DESC], …);
```

Para no permitir valores duplicados en el campo o campos de índice de diferentes registros, se utiliza la palabra reservada **UNIQUE**.

## Ejemplo

```sql
CREATE INDEX ndx_personas_nom ON clientes (nombre DESC);
CREATE INDEX ndx_part_nombre ON clientes (nombre(10));
CREATE UNIQUE INDEX ndx_personas_uni ON personas (nombre,direccion DESC);
```

Se aconseja crear índices en campos que:

- Contengan una gran cantidad de valores.
- Contengan una gran cantidad de nulos.
- Sean parte habitual de cláusulas WHERE, GROUP BY u ORDER BY.
- Sean parte de listados de consultas de grandes tablas sobre las que casi siempre se muestran como mucho un 4% de su contenido.

No se aconseja en campos que:

- Pertenezcan a tablas pequeñas
- No se usen a menudo en las consulta
- Pertenecen a tablas cuyas consultas muestran menos de un 4% del total de registros
- Pertenecen a tablas que se actualizan frecuentemente.
- Se utilizan en expresiones

Para ver los índices de una tabla:

```sql
SHOW INDEX FROM nombre_tabla;
```

## ELIMINACIÓN DE INDICES

```sql
DROP INDEX indice ON nombre_tabla;
```

## Ejemplo

```sql
DROP INDEX ndx_personas_nom ON clientes;
```
