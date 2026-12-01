# Exportación de datos a ficheros en MySQL y MariaDB

## 1. Introducción

MySQL y MariaDB permiten exportar el resultado de una consulta SQL a un fichero de texto. Esta funcionalidad resulta útil para intercambiar información con otras aplicaciones, realizar copias de datos o trabajar con hojas de cálculo.

La sentencia que se utiliza para exportar datos desde una tabla a un fichero es:

```sql
SELECT ... INTO OUTFILE
```

Esta operación es, en cierto modo, la inversa de `LOAD DATA INFILE`:

| Operación | Sentencia | Función |
|---|---|---|
| Importar | `LOAD DATA INFILE` | Cargar datos de un fichero en una tabla. |
| Exportar | `SELECT ... INTO OUTFILE` | Guardar el resultado de una consulta en un fichero. |

La sintaxis básica es compatible tanto con MySQL como con MariaDB.

## 2. Sintaxis de SELECT INTO OUTFILE

```sql
SELECT columnas
FROM tabla
INTO OUTFILE 'ruta_del_fichero'
[FIELDS
    TERMINATED BY 'caracter_separador'
    [[OPTIONALLY]ENCLOSED BY 'caracter_comillas']
    [ESCAPED BY 'caracter_escape']
]
[LINES
    TERMINATED BY 'final_de_linea'];
```

Las opciones principales son:

- **`INTO OUTFILE`**: indica la ruta y el nombre del fichero que se va a crear.
- **`FIELDS TERMINATED BY`**: establece el carácter que separa los campos. Para un CSV se suele utilizar una coma (`,`) o un punto y coma (`;`).
- **`ENCLOSED BY`**: indica el carácter que delimita los valores de los campos, normalmente las comillas dobles (`"`).
- **`ESCAPED BY`**: establece el carácter utilizado para escapar caracteres especiales.
- **`LINES TERMINATED BY`**: indica el carácter que separa los registros. Habitualmente se utiliza `\n`.

No es obligatorio especificar todas las opciones. Si se omiten, se aplican los valores predeterminados del servidor.

## 3. Exportar todos los campos de una tabla

Supongamos que tenemos una tabla llamada `empleados` con los siguientes campos:

- `id`: identificador del empleado.
- `nombre`: nombre del empleado.
- `apellidos`: apellidos del empleado.
- `edad`: edad del empleado.
- `salario`: salario del empleado.

Para exportar todos sus registros a un fichero CSV separado por punto y coma:

```sql
SELECT *
FROM empleados
INTO OUTFILE '/var/lib/mysql-files/empleados.csv'
FIELDS TERMINATED BY ';'
ENCLOSED BY '"'
LINES TERMINATED BY '\n';
```

El fichero generado tendrá un contenido similar al siguiente:

```csv
"1";"Juan";"García López";"25";"1800.50"
"2";"María";"Pérez Sánchez";"32";"2100.00"
"3";"Pedro";"Martínez Ruiz";"28";"1950.00"
```

En este ejemplo:

- Los campos están separados por punto y coma.
- Todos los valores aparecen delimitados por comillas dobles.
- Cada registro ocupa una línea diferente.

### 3.1. Exportar solamente algunos campos

También podemos indicar las columnas que queremos exportar:

```sql
SELECT nombre, apellidos, salario
FROM empleados
INTO OUTFILE '/var/lib/mysql-files/salarios.csv'
FIELDS TERMINATED BY ';'
ENCLOSED BY '"'
LINES TERMINATED BY '\n';
```

En este caso, el fichero contendrá únicamente el nombre, los apellidos y el salario de cada empleado.

### 3.2. Exportar los resultados de una consulta

No es necesario exportar todos los registros de una tabla. Podemos utilizar `WHERE`, `ORDER BY` y otras cláusulas de SQL para seleccionar y ordenar los datos que queremos guardar.

Por ejemplo, para exportar solamente los empleados cuyo salario sea superior a 2.000 euros:

```sql
SELECT *
FROM empleados
WHERE salario > 2000
INTO OUTFILE '/var/lib/mysql-files/empleados_salario.csv'
FIELDS TERMINATED BY ';'
ENCLOSED BY '"'
LINES TERMINATED BY '\n';
```

También podemos ordenar los registros antes de exportarlos:

```sql
SELECT nombre, apellidos, salario
FROM empleados
ORDER BY salario DESC
INTO OUTFILE '/var/lib/mysql-files/salarios_ordenados.csv'
FIELDS TERMINATED BY ';'
ENCLOSED BY '"'
LINES TERMINATED BY '\n';
```

## 4. Consideraciones y restricciones

Al utilizar `SELECT INTO OUTFILE` debemos tener en cuenta varios aspectos:

### 4.1. El fichero se crea en el servidor

La ruta indicada corresponde al sistema de archivos del equipo donde se está ejecutando el servidor MySQL o MariaDB, no necesariamente al ordenador desde el que nos conectamos.

Por ejemplo:

```sql
INTO OUTFILE '/var/lib/mysql-files/empleados.csv'
```

crea el fichero en el servidor, dentro de esa carpeta.

### 4.2. Permisos de escritura

El usuario de MariaDB o MySQL necesita tener el privilegio `FILE` para realizar exportaciones mediante `INTO OUTFILE`.

Además, el proceso del servidor debe tener permisos del sistema operativo para escribir en la carpeta de destino.

### 4.3. Variable secure_file_priv

La variable `secure_file_priv` puede limitar las carpetas desde las que se pueden importar ficheros o en las que se pueden exportar.

Podemos consultar su valor mediante:

```sql
SHOW VARIABLES LIKE 'secure_file_priv';
```

Si devuelve una ruta, normalmente será la carpeta permitida para estas operaciones. Si devuelve `NULL`, las operaciones de importación y exportación mediante ficheros están deshabilitadas. La configuración concreta depende del servidor.

### 4.4. No se pueden sobrescribir ficheros existentes

`SELECT INTO OUTFILE` no permite sobrescribir un fichero que ya existe.

Si intentamos exportar de nuevo utilizando el mismo nombre y ruta, se producirá un error. Tendremos que utilizar otro nombre o eliminar previamente el fichero existente, siempre que tengamos los permisos necesarios.

### 4.5. La exportación no incluye los encabezados

La sentencia `SELECT INTO OUTFILE` exporta los registros obtenidos por la consulta, pero no añade automáticamente una primera fila con los nombres de las columnas.

Si necesitamos encabezados, podemos incluirlos expresamente mediante una consulta adicional, teniendo en cuenta que los valores de esa primera fila serán texto.

## 5. Importar posteriormente el fichero exportado

Un fichero generado con `SELECT INTO OUTFILE` se puede importar posteriormente mediante `LOAD DATA INFILE`, siempre que se utilice una configuración de separadores, comillas y finales de línea compatible.

Por ejemplo:

```sql
LOAD DATA INFILE '/var/lib/mysql-files/empleados.csv'
INTO TABLE empleados_copia
FIELDS TERMINATED BY ';'
ENCLOSED BY '"'
LINES TERMINATED BY '\n';
```

Para que la importación sea correcta:

1. La tabla de destino debe existir.
2. Las columnas deben ser compatibles con los datos exportados.
3. El orden de las columnas debe coincidir con el orden del fichero, salvo que se indique explícitamente una lista de columnas.
4. Los separadores y delimitadores deben coincidir con los utilizados en la exportación.

!!!tip "Para recordar"
    - **Importar:** `LOAD DATA INFILE` (fichero → tabla).
    - **Exportar:** `SELECT ... INTO OUTFILE` (consulta → fichero).
    - Las comillas del CSV no determinan el tipo de dato de las columnas.
    - `ENCLOSED BY` se aplica a todos los campos.
    - El fichero se crea en el servidor, no necesariamente en el equipo cliente.
    - No se puede sobrescribir un fichero existente mediante `INTO OUTFILE`.

Estas sentencias se pueden utilizar tanto en **MySQL** como en **MariaDB**, con las consideraciones de permisos y configuración propias de cada instalación.
