# Consultas de Selección con Condiciones

En el apartado anterior hemos aprendido a realizar consultas mediante `SELECT` para recuperar información de una o varias columnas de una tabla.

Sin embargo, en muchas ocasiones no necesitamos consultar todos los registros de una tabla, sino únicamente aquellos que cumplen determinadas condiciones.

Por ejemplo:

- Mostrar los empleado que viven en Alicante.
- Consultar los empleados cuyo salario sea superior a 1.500 €.
- Obtener los productos cuyo precio esté comprendido entre 10 € y 50 €.
- Mostrar los empleado cuyo apellido comience por la letra «G».
- Consultar los empleados que no tienen asignado ningún departamento.

Para realizar este tipo de consultas utilizaremos la cláusula `WHERE`, que permite establecer condiciones para seleccionar los registros que queremos recuperar.

## La cláusula WHERE

La cláusula `WHERE` permite establecer una condición que deben cumplir los registros para aparecer en el resultado de una consulta.

**Sintaxis:**

```sql
SELECT [ALL | DISTINCT] columna1, columna2, ...
FROM nombre_tabla
WHERE condicion;
```

La condición se evalúa para cada registro de la tabla. Solamente se mostrarán aquellos registros para los que la condición sea verdadera (`TRUE`).

**Ejemplo:**

Mostrar los empleados que tienen un hijo.

```sql
SELECT *
FROM empleado
WHERE numhi = 1;
```

En este caso, la consulta devuelve todos los registros de la tabla `empleado` cuya columna `numhi` contiene el valor `1`.

## Operadores de comparación

Los operadores de comparación permiten comparar dos valores y obtener un resultado lógico: verdadero o falso (teniendo en cuenta también el valor desconocido cuando interviene `NULL`).

Los operadores de comparación más habituales son:

| Operador | Descripción |
|:---:|---|
| `=` | Igual que. |
| `<>` o `!=` | Distinto de. |
| `>` | Mayor que. |
| `<` | Menor que. |
| `>=` | Mayor o igual que. |
| `<=` | Menor o igual que. |

**Ejemplos:**

Mostrar los empleados que tengan menos de 2 hijos.

```sql
SELECT NomEmp, numhi
FROM empleado
WHERE numhi < 2;
```

Mostrar los empleados que no tengan un hijo.

```sql
SELECT *
FROM empleado
WHERE numhi <> 1;
```

Mostrar el código de departamento y su nombre cuyo presupuesto anual sea inferior o igual a 7.000.000 €.

```sql
SELECT coddep, nomdep
FROM departamento
WHERE preanu <= 150000;
```

!!! warning "Cuidado con los tipos de datos"
    Los valores de tipo carácter deben escribirse entre comillas simples (`'Alicante'`), mientras que los valores numéricos se escriben sin comillas (`1500`).
    Para comparar fechas también se pueden utilizar los operadores de comparación, utilizando el formato de fecha correspondiente, por ejemplo: `'2026-01-15'`.

## Operadores lógicos

Los operadores lógicos permiten combinar varias condiciones en una misma consulta.

Los tres operadores principales son `AND`, `OR` y `NOT`.

### AND

El operador `AND` permite combinar dos o más condiciones. Todas las condiciones deben cumplirse para que el registro aparezca en el resultado.

| Condición 1 | Condición 2 | Resultado |
|:---:|:---:|:---:|
| TRUE | TRUE | TRUE |
| TRUE | FALSE | FALSE |
| FALSE | TRUE | FALSE |
| FALSE | FALSE | FALSE |

**Ejemplo:**

Mostrar los empleados cuyo salario sea superior a 1.500 € y que trabajen en el departamento `VENZS`.

```sql
SELECT *
FROM empleado
WHERE SalEmp > 1500 AND CodDep = 'venzs';
```

Solamente aparecerán los empleados que cumplan simultáneamente ambas condiciones.

### OR

El operador `OR` permite combinar varias condiciones. Es suficiente con que se cumpla una de ellas para que el registro aparezca en el resultado.

| Condición 1 | Condición 2 | Resultado |
|:---:|:---:|:---:|
| TRUE | TRUE | TRUE |
| TRUE | FALSE | TRUE |
| FALSE | TRUE | TRUE |
| FALSE | FALSE | FALSE |

**Ejemplo:**

Mostrar los empleado que residen en Alicante o en Orihuela.

```sql
SELECT *
FROM empleado e 
WHERE  poblacion = 'Alicante' OR poblacion = 'Orihuela';
```

La consulta devuelve los empleado que cumplen cualquiera de las dos condiciones.

### NOT

El operador `NOT` permite negar una condición. Devuelve el resultado contrario al de la condición original.

| Condición | Resultado de NOT |
|:---:|:---:|
| TRUE | FALSE |
| FALSE | TRUE |

**Ejemplo:**

Mostrar los empleado que no residen en Alicante.

```sql
SELECT *
FROM empleado
WHERE NOT poblacion = 'Alicante';
```

Esta consulta es equivalente a:

```sql
SELECT *
FROM empleado
WHERE poblacion <> 'Alicante';
```

!!! tip "Uso de los operadores lógicos"
    Podemos combinar tantos operadores lógicos como necesitemos para construir condiciones más complejas.
    Es recomendable utilizar paréntesis cuando combinemos `AND` y `OR` para dejar claro el orden en el que queremos evaluar las condiciones.

## Operador BETWEEN

El operador `BETWEEN` permite comprobar si un valor se encuentra dentro de un intervalo determinado.

**Sintaxis:**

```sql
columna BETWEEN valor_inicial AND valor_final
```

Los valores inicial y final están incluidos en el intervalo.

**Ejemplo:**

Mostrar los empleados cuyo salario esté comprendido entre 1.200 € y 2.500 €, ambos inclusive.

```sql
SELECT *
FROM empleado
WHERE salemp BETWEEN 1200 AND 2500;
```

Esta consulta es equivalente a:

```sql
SELECT *
FROM empleado
WHERE salemp >= 1200 AND salemp <= 2500;
```

También podemos utilizar `NOT BETWEEN` para seleccionar los valores que se encuentran fuera del intervalo.

**Ejemplo:**

Mostrar los empleados cuyo salario no esté comprendido entre 1.200 € y 2.500 €.

```sql
SELECT *
FROM empleado
WHERE salemp NOT BETWEEN 1200 AND 2500;
```

!!! note "Recuerda"
    `BETWEEN` incluye los dos extremos del intervalo. Por tanto, un salario de 1.200 € o de 2.500 € también aparecerá en el resultado.

## Operador IN

El operador `IN` permite comprobar si un valor coincide con alguno de los valores de una lista.

**Sintaxis:**

```sql
columna IN (valor1, valor2, valor3, ...)
```

**Ejemplo:**

Mostrar los empleados que residen en Alicante, Rojales o Murcia.

```sql
SELECT *
FROM empleado
WHERE poblacion IN ('Alicante', 'Rojales', 'Murcia');
```

Esta consulta es equivalente a:

```sql
SELECT *
FROM empleado
WHERE poblacion = 'Alicante'
   OR poblacion = 'Rojales'
   OR poblacion = 'Murcia';
```

También podemos utilizar `NOT IN` para seleccionar los registros cuyo valor no se encuentre en la lista.

**Ejemplo:**

Mostrar los empleados que no residen en Alicante, Rojales ni Murcia.

```sql
SELECT *
FROM empleado
WHERE poblacion NOT IN ('Alicante', 'Rojales', 'Murcia');
```

!!! tip "Consejo"
    Cuando necesitamos comparar una misma columna con varios valores, `IN` permite escribir consultas más sencillas y legibles que utilizando múltiples operadores `OR`.

## Operador LIKE

El operador `LIKE` permite realizar comparaciones de cadenas de caracteres mediante patrones de búsqueda.

A diferencia del operador `=`, que necesita que el valor coincida exactamente, `LIKE` permite buscar cadenas que cumplan un determinado patrón.

Para construir estos patrones se utilizan dos caracteres comodín:

| Comodín | Significado |
|:---:|---|
| `%` | Representa cualquier cantidad de caracteres, incluido ninguno. |
| `_` | Representa exactamente un carácter. |

### Utilización del comodín %

El comodín `%` permite sustituir cualquier cantidad de caracteres.

**Ejemplos:**

Mostrar los empleados cuyo nombre comience por la letra «G».

```sql
SELECT *
FROM empleado
WHERE nomemp LIKE 'G%';
```

El patrón `'G%'` indica que el nombre debe comenzar por la letra G, seguida de cualquier cantidad de caracteres.

Mostrar los empleado cuyo nombre termine en «sa».

```sql
SELECT *
FROM empleado
WHERE nomemp LIKE '%sa';
```

Mostrar los empleados cuyo nombre contenga la secuencia «ar» en cualquier posición.

```sql
SELECT *
FROM empleado
WHERE nomemp LIKE '%ar%';
```

### Utilización del comodín _

El comodín `_` representa exactamente un carácter.

**Ejemplo:**

Mostrar los empleado cuya población tenga ocho caracteres y comience por «Al».

```sql
SELECT *
FROM empleado
WHERE poblacion LIKE 'Al______';
```

El patrón `'Al______'` representa una cadena que comienza por `Al` y tiene exactamente dos caracteres adicionales.

### Combinación de comodines

Podemos combinar los dos comodines para construir patrones más específicos.

**Ejemplo:**

Mostrar los empleados cuyo segundo carácter sea una «a».

```sql
SELECT *
FROM empleado
WHERE nomemp LIKE '_a%';
```

**Ejemplo:**

Mostrar los empleados cuya poblacion tenga exactamente siete caracteres.

```sql
SELECT *
FROM empleado
WHERE poblacion LIKE '_______';
```

También podemos utilizar `NOT LIKE` para seleccionar los registros que no coincidan con un patrón.

**Ejemplo:**

Mostrar los empleados cuyo nombre no comience por la letra «M».

```sql
SELECT *
FROM empleado
WHERE nomemp NOT LIKE 'M%';
```

!!! note "Mayúsculas y minúsculas"
    En MySQL y MariaDB, el comportamiento de `LIKE` respecto a las mayúsculas y minúsculas depende de la intercalación (*collation*) utilizada por la columna.
    En muchas configuraciones habituales, las comparaciones no distinguen entre mayúsculas y minúsculas.

## Comparación con valores NULL

En una base de datos podemos encontrar columnas que contienen valores `NULL`, que representan la ausencia de un valor o un valor desconocido.

Es importante recordar que `NULL` no es lo mismo que cero (`0`), una cadena vacía (`''`) o un espacio en blanco.

Para comprobar si una columna contiene un valor nulo debemos utilizar los operadores:

- `IS NULL`: comprueba si el valor es nulo.
- `IS NOT NULL`: comprueba si el valor no es nulo.

**Ejemplo:**

Mostrar los empleados que no tienen asignado ningún departamento.

```sql
SELECT *
FROM empleado
WHERE coddep IS NULL;
```

Mostrar los empleados que tienen asignado un departamento.

```sql
SELECT *
FROM empleado
WHERE coddep IS NOT NULL;
```

!!! danger "No utilizar = NULL"
    No debemos utilizar los operadores `=` o `<>` para comparar con `NULL`.
    La siguiente consulta es incorrecta:
    ```sql
    SELECT *
    FROM empleados
    WHERE coddep = NULL;
    ```
    La forma correcta es:
    ```sql
    SELECT *
    FROM empleados
    WHERE coddep IS NULL;
    ```
    Esto se debe a que `NULL` representa un valor desconocido y las comparaciones ordinarias con él no devuelven verdadero ni falso, sino un resultado desconocido (`UNKNOWN`).

## Combinación de condiciones

En una consulta podemos combinar diferentes operadores de comparación y operadores lógicos para construir condiciones más complejas.

Es importante conocer la precedencia de los operadores, ya que determina el orden en el que se evalúan las condiciones.

El orden de precedencia de los operadores lógicos es:

1. `NOT`
2. `AND`
3. `OR`

Los paréntesis permiten modificar este orden y agrupar las condiciones que queremos evaluar conjuntamente.

**Ejemplo 1:**

Mostrar los empleados que trabajan en el departamento 'VENZS' o 'PROZS' y cuyo salario sea superior a 1.100 €.

```sql
SELECT *
FROM empleado
WHERE (coddep = 'VENZS' OR coddep = 'PROZS')
  AND salemp > 1100;
```

Primero se evalúa la condición entre paréntesis y, posteriormente, se comprueba que el salario sea superior a 1.100 €.

**Ejemplo 2:**

Mostrar los empleado que residen en Alicante y cuyo nombre comienza por «S» o «M».

```sql
SELECT *
FROM empleado
WHERE poblacion = 'Alicante'
  AND (nomemp LIKE 'S%' OR nomemp LIKE 'M%');
```

En este caso, el cliente debe residir en Alicante y, además, su nombre debe comenzar por A o por M.

!!! warning "Cuidado con los paréntesis"
    No es lo mismo escribir:
    ```sql
    WHERE coddep = 'VENZS' OR coddep = 'PROZS'
      AND salemp > 1100;
    ```
    Que escribir:
    ```sql
    WHERE (coddep = 'VENZS' OR coddep = 'PROZS')
      AND salemp > 1100;
    ```
    En la primera consulta, `AND` tiene prioridad sobre `OR`. Por tanto, se seleccionarán todos los empleados del departamento 'VENZS', independientemente de su salario, y también los empleados del departamento 'PROZS' cuyo salario sea superior a 1.100 €.
    En la segunda consulta, el salario superior a 1.100 € es una condición obligatoria para los dos departamentos.
    Por este motivo, es recomendable utilizar paréntesis para evitar ambigüedades y facilitar la lectura de las consultas.
