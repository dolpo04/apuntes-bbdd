
La sentencia `SELECT` permite la recuperación de datos de un **SGBDR**. No modifica los datos de la base de datos. Es la sentencia más versátil de todo SQL y por tanto la más compleja de todas.

## SINTAXIS

```sql
SELECT {* | [DISTINCT] {columna | expresión} [[AS]alias], ... }
FROM tabla
[WHERE condición]
[GROUP BY col1 [, col2] ...]
[HAVING predicado grupo]
[ORDER BY col-n| pos-n [ASC|DESC] , col-m| pos-m [ASC|DES]...]
[LIMIT {[offset,] row_count | row_count OFFSET offset}]
```

- **SELECT**: Cláusula que indica la lista de columnas (*, todas) a recuperar con supresión (DISTINCT) o no de filas repetidas.
- **FROM**: Cláusula que indica la tabla o tablas de donde se obtienen los datos.
- **WHERE**: Predicado que indica la condición que han de cumplir las filas.
- **GROUP BY**: Agrupamiento de filas por valor común en columna/s.
- **HAVING**: Predicado que indica la condición que han de cumplir los grupos.
- **ORDER BY**: Ordena los resultados de consulta según columnas resultantes.
- **LIMIT**: La clausula Limit permite escoger un rango de resultados a mostrar

El resultado siempre es una tabla.

**Ejemplos**

```sql
SELECT * FROM empleado;
```

Mostraría todos los datos (con el * hacemos referencia a todas las columnas) de la tabla empleados.

```sql
SELECT codemp, nomemp FROM empleado;
```

Mostraría el número y nombre de todos los empleados.

Con `DISTINCT` eliminamos filas repetidas.

```sql
-- si consulatamos los departamentos en la tabla empleados...

SELECT Coddep FROM empleado;

-- nos saldrán algunos valores repetidos, ya que es normal que varios empleados pertenezcan al mismo dpto.

SELECT DISTINCT Coddep FROM empleado;

-- con distinct hemos eliminado las repeticiones y ahora se muestran los dptos en los que trabajan los empleados.
```

Con `AS` le damos un alias a las columnas.

```sql

SELECT DISTINCT Coddep AS 'Código de Departamento' FROM empleado;
```