La BD mysql es la bd principal del servidor. Corresponde a lo que se conoce como diccionario de datos. Para poder usarla y hacer consultas sobre ella, debemos indicar a MySQL que queremos trabajar con dicha BD:

`mysql>use mysql;`

Los privilegios globales de los usuarios se guardan en las tablas user, db y host. A nivel de los objetos que contienen datos, también existen las tablas `TABLES_PRIV` y `COLUMNS_PRIV`.

Por ejemplo, es posible consultar los permisos concedidos a Pepito (vistos anteriormente con el comando SHOW GRANT), consultando esta tabla:

Los privilegios del usuario actual pueden visualizarse mediante el comando:

`mysql> SHOW GRANTS;`

O para un usuario en particular:

```sql
mysql> SHOW GRANTS FOR Pepito@127.0.0.1;
mysql> SELECT * FROM mysql.tables_priv;
```

La tabla tables_priv, corresponde a los permisos de los usuarios a nivel de tablas, es decir, en que tablas puede hacer consultas cada usuario. La tabla columns_priv, corresponde con los permisos a nivel de columna. En la tabla db se encuentran los permisos que tiene cada usuario en una determinada BD y en la tabla user están los usuarios del sistema y los permisos globales.

```sql
mysql>SELECT * FROM user;
```

muestra todos los usuarios de MySQL, el host desde el que está permitido que se conecte, la contraseña y si tiene o no privilegios globales para hacer selects, inserts... y apagar/reiniciar...el servidor.

El signo % en MySQL es un comodín, así que si para un usuario especificamos en el campo host el signo %, queremos decir que podrá acceder desde cualquier host.

Los permisos pueden darse en varios niveles:

- Nivel global 
Los permisos globales se aplican a todas las bases de datos de un servidor dado. Estos permisos se almacenan en la tabla **mysql.user**.

`GRANT ALL ON *.*`

y

`REVOKE ALL ON *.*`

otorgan y quitan solo permisos globales.

```sql
GRANT privilegios ON *.* TO usuario@host_cliente;
```

- Nivel de base de datos 

Los permisos de base de datos se aplican a todos los objetos en una base de datos dada. Estos permisos se almacenan en las tablas mysql.db y mysql.host . GRANT ALL ON db_name.* y REVOKE ALL ON db_name.* otorgan y quitan sólo permisos de bases de datos.

```sql
GRANT privilegios ON mi_db.* TO usuario@host_cliente;
```

- Nivel de tabla 
Los permisos de tabla se aplican a todas las columnas en una tabla dada. Estos permisos se almacenan en la tabla mysql.tables_priv . GRANT ALL ON db_name.tbl_name y REVOKE ALL ON db_name.tbl_name otorgan y quitan permisos sólo de tabla.

```sql
GRANT privilegios ON mi_db.mi_tabla TO usuario@host_cliente;
```

-Nivel de columna

Los permisos de columna se aplican a columnas en una tabla dada. Estos permisos se almacenan en la tabla mysql.columns_priv. Usando REVOKE, debe especificar las mismas columnas que se otorgaron los permisos.

En cada acceso que se produce al servidor MySQL, en primer lugar se compara la entrada con la tabla user para ver si existe coincidencia con el nombre de usuario, host y contraseña. Si es así, se autoriza el login. Si una vez realizada la conexión el usuario realiza una consulta sql, MySQL compara primero los permisos del usuario en la tabla user, y si carece de ellos, consulta a la tabla bd para comprobar si hay permisos específicos para ese usuario, host y base de datos. Si tampoco están ahí los permisos necesarios, consulta por último las tablas Tables_priv y Columns_priv. Si tampoco los encuentra, genera un mensaje de error.

De esta manera se realizan dos filtros independientes, uno para admitir la conexión, y otro para cada consulta.
