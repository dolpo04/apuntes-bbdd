Una vista es una tabla sin contenido, totalmente virtual, que devuelve las filas resultado de ejecutar una consulta SQL. La diferencia con una consulta ejecutada directamente es que, mientras cada sentencia SQL enviada al SGBD tiene que pasar por un proceso de compilación, la vista es una consulta cuya definición ha sido almacenada previamente y que ya ha sido compilada, siendo por tanto el tiempo de ejecución bastante menor. También tiene una implicación importante en el hecho de que un usuario podría no tener acceso a la información de varias tablas y, sin embargo, sí teneracceso a la vista que consulta esas tablas, proporcionando de esta manera un acceso controlado solo a determinadas filas y columnas de esas tablas.

Una vista es un mecanismo para almacenar y reutilizar una consulta útil y acceder a ella como si fuese una tabla normal y corriente. La complejidad subyacente de la consulta queda oculta y simplemente se pueden seleccionar las columnas de esta tabla virtual.

Dos son las principales razones por las que podemos crear vistas.

- Seguridad: nos pueden interesar que los usuarios tengan acceso a una parte de la información que hay en una tabla, pero no a toda la tabla.

- Comodidad: el modelo relacional no es el más cómodo para visualizar los datos, lo que nos puede llevar a tener que escribir complejas sentencias SQL. Tener una vista nos simplifica esta tarea.

Las vistas no tienen una copia física de los datos, son consultas a los datos que hay en las tablas, por lo que si actualizamos los datos de una vista, estamos actualizando realmente la tabla, y si actualizamos la tabla estos cambios serán visibles desde la vista.

## SINTAXIS

La sintaxis para crear una vista es la siguiente:

```sql
CREATE
    [ OR REPLACE ]
    [ ALGORITHM = {UNDEFINED | MERGE | TEMPTABLE} ]
    [ DEFINER = { user | CURRENT_USER | role | CURRENT_ROLE } ]
    [ SQL SECURITY { DEFINER | INVOKER } ]
    VIEW [ IF NOT EXISTS ] view_name [ (column_list) ]
    AS select_statement
    [ WITH [CASCADED | LOCAL] CHECK OPTION ]
```

Recuerda que las palabras reservadas que aparecen entre corchetes [] son opcionales. La | indica elegir una opción entre las posibles alternativas.

La sentencia anterior crea una nueva vista o reemplaza una existente (cláusula `OR REPLACE`) si esta ya existiera.

El creador de la vista debe estar autorizado para poder crear vistas, es decir, poseer el privilegio `CREATE VIEW`.

El resto de cláusulas de creación de vistas:

- `ALGORITHM` permite elegir entre dos modos de ejecución: `MERGE` o `TEMPTABLE`. Si se utiliza `MERGE`, las consultas que se ejecutan sobre la vista se combinan con la consulta de definición de la vista para crear una nueva consulta. Si se usa `TEMPTABLE`, se utiliza la definición de la vista para crear una tabla temporal donde se almacenan los datos (y por tanto las consultas se ejecutan sobre esta tabla temporal). Es una cláusula opcional. Si no se especifica o se define como `UNDEFINED`, MySQL analizará la mejor opción posible, generalmente `MERGE` pues el inconveniente que presenta la opción `TEMPTABLE` es que las tablas temporales sobre las que trabaja no tienen índices y por tanto el rendimiento de las consultas puede ser inferior si se utiliza esta opción.

- `DEFINER` especifica el propietario de la vista. Por defecto es el usuario actual (`CURRENT_USER`).

- `SQL SECURITY` (a partir de MySQL 5.1.2) especifica el modo de interactuar con la vista. Se puede precisar que las consultas que se efectúen sobre la vista se traten con los privilegios del propietario de la vista `DEFINER` o con los privilegios de quien ejecute las consultas sobre la vista `INVOKER`; la primera de las dos anteriores es la opción por defecto.

- `nombre_vista` es el nombre que se da a la vista, no debe ser el mismo que el utilizado para una tabla. Si se desea crear la vista en otra base de datos distinta de la actual entonces deberá especificarse la base de datos mediante la siguiente notación: base_datos.nombre_vista.

- `lista_columnas` son los nombres de columnas que va a contener la vista. Si no se ponen, se entenderá que serán todas las columnas que devuelva la sentencia `SELECT` de consulta; esta última determinará las columnas y tablas que aparecerán en la vista; si se indica la lista de columnas deberá hacerse separada por comas y el número de nombres debe ser el mismo que el número de columnas devuelto por la sentencia `SELECT`. Al igual que las tablas, las vistas no pueden tener nombres de columnas duplicados. Las columnas devueltas por la sentencia `SELECT` pueden ser simples referencias a columnas de la tabla, pero también pueden ser expresiones conteniendo funciones, constantes, operadores, etc.

- `WITH CHECK OPTION` añade una opción de seguridad a la hora de realizar operaciones de manipulación de datos utilizando vistas. Utilizando `LOCAL` los datos que se inserten a través de la vista deben respetar solamente las restricciones de la vista. Si se especifica `CASCADED` en el momento de la creación de la vista entonces deben respetarse las restricciones de la vista fuente o “padre” a partir de la cual fue creada. La opción por defecto es `CASCADED`.

La ejecución del `CREATE VIEW` provoca que se compile la sentencia select y que se almacene con el nombre nombre_vista. Los nombres de las columnas de la vista se pueden especificar mediante lista_columnas. Si se especifica la lista de columnas, cada columna tendrá el alias correspondiente, si no, se obtendrá el nombre devuelto por la consulta. Si la vista ya existe, se puede reemplazar con `OR REPLACE`.

Por ejemplo, si tenemos esta consulta para obtener datos de dos tablas:

```sql
SELECT e.nomemp, e.fecnaemp, e.salemp,d.nomdep
FROM empleado e, departamento d
WHERE e.coddep = d.coddep;
```

Una vista equivalente sería:

```sql
CREATE OR REPLACE VIEW v_emp_dep AS
SELECT e.nomemp,ve.fecnaemp, e.salemp,d.nomdep
FROM empleado e, departamento d
WHERE e.coddep=d.coddep;
```

Uso de la vista:

```sql
SELECT * FROM v_emp_dep;
```

Otros ejemplos de vistas:

```sql
CREATE OR REPLACE VIEW v_emp_admzs AS
SELECT nomemp,fecnaemp,salemp,coddep
FROM empleado
WHERE coddep='ADMZS';
```

Esta vista contiene el nombre, fecha de nacimiento, salario y departamento de los empleados del departamento ADMZS.

```sql
CREATE OR REPLACE VIEW v_emp_antig AS
SELECT nomemp, coddep, YEAR(CURRENT_DATE) - YEAR(fecnaemp) AS Antigüedad
FROM empleado;
```

Esta vista contiene los años de antigüedad de los empleados.

```sql
CREATE VIEW v_estadist AS
SELECT COUNT(*) AS 'Total empleados', AVG(salemp) AS 'Media Salarios'
FROM empleado;
```

Esta vista contiene el total de empleados y la media de los salarios.

La base de datos `information_schema`, contiene datos acerca de los datos, es decir información sobre todos los objetos de las bases de datos existentes en el servidor, es lo que se conoce como **DICCIONARIO DE DATOS o CATÁLOGO del SISTEMA**. La información que contienen sus tablas es de sólo lectura; realmente no se trata de tablas sino de vistas. **VIEWS** contiene todas las características de las vistas existentes en las bases de datos del servidor MySQL.

Si sólo queremos conocer las vistas existentes en la base de datos empleados, se podría obtener así:

```sql
SELECT * FROM information_schema.VIEWS WHERE table_schema='empleados';
```

## Modificación  de una Vista

La sintaxis es muy similar a la de creación:

```sql
ALTER
    [ALGORITHM = {UNDEFINED | MERGE | TEMPTABLE}]
    [DEFINER = { user | CURRENT_USER }]
    [SQL SECURITY { DEFINER | INVOKER }]
    VIEW view_name [(column_list)]
    AS select_statement
    [WITH [CASCADED | LOCAL] CHECK OPTION]
```

Llamada a una vista incluyendo ordenación:

```sql
SELECT   *
FROM  v_emp_dep
ORDER BY nomdep,nomemp;
```

Podemos modificar la vista para incluir la ordenación de dos formas:

```sql
CREATE OR REPLACE VIEW v_emp_dep AS
SELECT e.nomemp,e.fecnaemp,e.salemp,d.nomdep
FROM empleado e, departamento d
WHERE e.coddep=d.coddep
ORDER BY nomemp,nomdep;
```

O:

```sql
ALTER VIEW v_emp_dep AS
SELECT e.nomemp,e.fecnaemp,e.salemp,d.nomdep
FROM empleado e, departamento d
WHERE e.coddep=d.coddep
ORDER BY nomemp,nomdep;
```

## Detalles de una Vista

```sql
SHOW CREATE VIEW v_emp_dep;
```

## Eliminación de una Vista

```sql
DROP VIEW IF EXISTS v_emp_dep;
```

## Operaciones sobre vistas. Restricciones.

Antes de indicar las operaciones que se pueden realizar sobre las vistas y sus restricciones, apuntar las normas más importantes a tener en cuenta a la hora de crear vistas:

- La sentencia SELECT de creación de la vista no puede hacer referencia en la cláusula FROM   una tabla temporal (TEMPORARY TABLE).

- La sentencia SELECT no puede referirse a variables de usuario o de sistema.

- Cualquier tabla o vista a la que referencia la nueva vista debe existir previamente.

### Actualización

En general, si una vista está basada en una sola tabla, al modificar la vista se está modificando directamente la tabla. Ejemplo: Si tenemos la siguiente vista:

```sql
CREATE VIEW v_emp AS 
SELECT codemp, nomemp,extelemp
FROM empleado;
```

Cualquiera de las dos actualizaciones siguientes nos lleva al mismo resultado:

```sql
UPDATE empleado
SET extelemp='111'
WHERE extelemp IS NULL;
```

```sql
UPDATE v_emp
SET extelemp='111'
WHERE extelemp IS NULL;
```

La diferencia está en que sentencia de la derecha se está modificando la tabla empleados a través de la vista y en la de la izquierda se hace directamente a través de la tabla. ¿Es posible poder realizar actualizaciones de las tablas a través de las vistas? No siempre. Depende de la sentencia SELECT que construye la vista a partir de la tabla. Antes de ver algunas restricciones ¿Cómo se puede averiguar si se pueden modificar datos de una tabla a través de una vista? Muy sencillo, consultando el diccionario de datos o lo que es lo mismo, la base de datos information_schema.

La columna `IS_UPDATABLE` de la vista `VIEWS` nos indica si a través de una vista puedo modificar (YES) o no una tabla.

```sql
SELECT TABLE_NAME, IS_UPDATABLE
FROM information_schema.VIEWS
WHERE TABLE_SCHEMA='empleados';
```

Hay una serie de restricciones a tener en cuenta. Si se da alguna de las características siguientes en la sentencia SELECT que construye la vista a partir de la tabla, la vista no es actualizable:

- Contiene funciones de agregado como SUM(), MIN(), MAX(), COUNT().
- Contiene la cláusula DISTINCT o GROUP BY o HAVING o UNION u ORDER BY.

### Inserción

Siempre que no nos dejemos de rellenar los campos obligatorios de la tabla base podremos hacer inserciones a través de la vista.

`[WITH CHECK OPTION]`

Esta cláusula permite añadir cierta seguridad a las vistas. Veámoslo con un ejemplo:

```sql
CREATE OR REPLACE VIEW v_emp_admzs AS
SELECT * FROM empleado
WHERE coddep='ADMZS';
```

La sentencia anterior crea una vista con todos los datos de los empleados del Departamento ADMZS. A través de esta vista se puede realizar cualquier operación de manipulación de la tabla base empleados. Por eso, estas dos instrucciones son totalmente correctas:

```sql
INSERT INTO v_emp_admzs (coddep, nomemp)
VALUES ('ADMZS','Usera Valverde, Santiado');

INSERT INTO v_emp_admzs (coddep, nomemp)
VALUES ('PROZS','Alegre y Olé, Francisco');
```

Pero en la segunda de ellas, hemos utilizado una vista que representa los empleados del departamento ADMZS para introducir un empleado que no cumple realmente la cláusula WHERE del SELECT de creación de la vista ya que su departamento es PROZS.

Si hubiéramos creado la vista de esta otra forma:

```sql
CREATE OR REPLACE VIEW v_emp_admzs AS
SELECT * FROM empleado
WHERE coddep='ADMZS'
WITH CHECK OPTION;
```

no hubiéramos tenido problemas en añadir al empleado Santiago Usera por ser del departamento ADMZS pero no nos hubiera dejado realizar la inserción del empleado Francisco Alegre dando mensaje de error ya que antes de hacer la inserción MySQL chequea que los datos a introducir cumplan con la condición de la cláusula WHERE de la sentencia SELECT de creación de la vista que seleccionaba las filas de empleados del departamento ADMZS y estamos intentando introducir un empleado de otro departamento:

```sql
mysql> INSERT INTO v_emp_admzs (coddep, nomemp) VALUES ('PROZS','Alegre y Olé, Francisco');
ERROR 1369 (HY000): CHECK OPTION failed 'empleados.v_emp_admzs' 
```

La cláusula `WITH CHECK OPTION` equivale a `WITH CASCADED CHECK OPTION` en caso de que no se especifique la opción `LOCAL`, al ser `CASCADED` la opción por defecto, y por tanto todas las vistas que se creen a partir de la vista v_emp_admzs deberán seguir respetando las restricciones de la cláusula `WHERE` de esta última.