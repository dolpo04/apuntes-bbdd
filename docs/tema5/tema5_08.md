[Documentación oficial MariaDB](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/inserting-loading-data/load-data-into-tables-or-index/load-data-infile)

[Documentación oficial MySQL](https://dev.mysql.com/doc/refman/9.7/en/load-data.html)

La sentencia `LOAD DATA INFILE` lee filas desde un fichero de texto a una tabla a gran velocidad.

**SINTAXIS**

```sql
LOAD DATA [LOW_PRIORITY | CONCURRENT] [LOCAL] INFILE 'file_name'
    [REPLACE | IGNORE]
    INTO TABLE tbl_name
    [CHARACTER SET charset_name]
    [{FIELDS | COLUMNS}
        [TERMINATED BY 'string']
        [[OPTIONALLY] ENCLOSED BY 'char']
        [ESCAPED BY 'char']
    ]
    [LINES
        [STARTING BY 'string']
        [TERMINATED BY 'string']
    ]
    [IGNORE number {LINES|ROWS}]
    [(col_name_or_user_var,...)]
    [SET col_name = expr,...]
```

La tabla debe existir previamente.

Podemos importar mediante la sentencia `LOAD DATA [LOCAL] INFILE` (la palabra `LOCAL` se utiliza cuando el fichero a importar está en el ordenador del cliente, y no se utiliza cuando el fichero está en el servidor). Así, dependiendo de dónde esté ubicado el archivo de texto (en el servidor o en otra localización) utilizaremos una de las siguientes sentencias:

```sql
LOAD DATA INFILE 'centro.txt' INTO TABLE centro;

LOAD DATA LOCAL INFILE 'd:/centro.txt' INTO TABLE centro;
```

Las palabras clave `REPLACE` y `IGNORE` controlan la manipulación de los registros de entrada que coincidan con registros existentes con valores de clave únicos.

Si se especifica `REPLACE`, las filas de entrada reemplazan a las filas existentes (en otras palabras, filas que tengan el mismo valor para un índice primario o único que una fila existente).

Si se especifica `IGNORE`, las filas de entrada que dupliquen una fila existente en un valor de clave único serán ignoradas. Si no se especifica ninguna de las dos opciones, el comportamiento depende de si se ha especificado o no la palabra clave `LOCAL`. Sin `LOCAL`, ocurrirá un error cuando se encuentre un valor de clave duplicado, y el resto del fichero de texto será ignorado. Con `LOCAL`, el comportamiento por defecto es el mismo que si se especifica `IGNORE`; esto es porque el servidor no tiene forma de parar la transmisión del fichero en el transcurso de la operación.

```sql
LOAD DATA LOCAL INFILE 'd:/centro.txt' REPLACE INTO TABLE centro;
```

Si se quiere ignorar la restricción de claves foráneas durante la carga se puede hacer uso de `SET FOREIGN_KEY_CHECKS…` antes de ejecutar `LOAD DATA`.

La sentencia `LOAD DATA` nos permite especificar cuál es el separador de columnas, y el separador de registros; por defecto el tabulador es el separador de columnas, y el salto de línea es el separador de registros, que en este caso son suficientes para que la sentencia `LOAD DATA` lea correctamente el archivo .txt.

```sql
LOAD DATA LOCAL INFILE 'd:/centro.txt' INTO TABLE centro FIELDS TERMINATED BY ',' ENCLOSED BY '"' LINES TERMINATED BY '\r\n' IGNORE 1 LINES;
```

`ENCLOSED BY '"'` es para indicar si hay campos de texto entrecomillados por ".

Si no se especifica la cláusula `LINES TERMINATED`, por defecto es lo mismo que si se escribe:

`LINES TERMINATED BY '\n'`

Nota: si se ha generado el fichero de texto en un sistema Windows se debe cambiar lo anterior por:

`LINES TERMINATED BY '\r\n'` ya que Windows usa dos caracteres como terminador de línea.

Algunos programas, como wordpad, pueden usar \r como terminador de línea.

La opción `IGNORE número LINES` se usa para ignorar líneas al comienzo del fichero. En el ejemplo anterior, se especifica `IGNORE 1 LINES` para ignorar una línea inicial de cabecera que contenga los nombres de columnas.
