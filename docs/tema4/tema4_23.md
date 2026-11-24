Podemos otorgar privilegios a los usuarios para manipular objetos de una base de datos mediante el comando `GRANT`. Asimismo, podemos denegarles permisos con el comando `REVOKE`.

La sintaxis del comando GRANT para MySQL es la siguiente:

```sql
GRANT tipo_privilegio [(columnas)] [, tipo_privilegio [(columnas]] …
ON {nombre_tabla | * | *.* | base_datos.* | base_datos.nombre_tabla}
TO usuario [IDENTIFIED BY 'password'] [, user_name [IDENTIFIED BY 'password'] …]
[WITH opcion [opcion] ... 
	opcion =
	GRANT OPTION |
	MAX_QUERIES_PER_HOUR count |
	MAX_UPDATES_PER_HOUR count |
	MAX_CONNECTIONT_PER_HOUR count |
	MAX_USER_CONNECTIONS count]
```

!!!tip "en MariaDB"
Si el usuario al que se le otorgan los privilegios no existe, el comando `GRANT` lo crea.
Esto no lo podemos hacer en MySQL.

Vamos a poner un ejemplo para poderlo ver más claro. Queremos crear un usuario llamado **usu01** con los permisos `insert, select, update, delete, create, drop y alter` sobre la base de datos **empleados**, y que solo se pueda conectar a ella desde cualquier máquina del dominio **ieslaencanta.es** (TO user01@’%.ieslaencanta.es’) usando una **contraseña** (IDENTIFIED BY 'usu01') con un límite de 10 consultas a la hora a cualquier tabla de la base de datos empleados:

```sql
GRANT insert, select, update, delete, create, drop, alter 
ON empleados.* 
TO usu01@'%.ieslaencanta.es' IDENTIFIED BY 'usu01' 
WITH MAX_QUERIES_PER_HOUR 10 MAX_UPDATES_PER_HOUR 10; 
```

Si queremos crear dos usuarios **usu02** y **usu03** con los permisos select e insert sobre tabla **centro** de la base de datos **empleados** y que sólo se pueda conectar a ella desde sus máquinas **pc316** y **pc317**, respectivamente, del dominio **ieslaencanta.es**:

```sql
GRANT insert, select 
ON empleados.centro 
TO usu02@'pc316.ieslaencanta.es' IDENTIFIED BY 'usu02',
usu03@'pc317.ieslaencanta.es' IDENTIFIED BY 'usu03';
```

Si queremos crear otro supersusuario, por ejemplo uno llamado SuperUsu con todos los privilegios sobre cualquier base de datos (ALL ON *.*) y que pueda conectar desde cualquier sitio (TO SuperUsu@"%")

```sql
GRANT ALL 
ON *.* 
TO SuperUsu@'%' IDENTIFIED BY 'SUpeRUsu' 
WITH GRANT OPTION;
```

`WITH GRANT OPTION` le permite ceder esos permisos a otros usuarios.

Para crear un usuario sin privilegios usaremos la sentencia:
```sql
GRANT USAGE ON *.* TO usu03 IDENTIFIED BY 'usu03clave';
```

La misma sentencia GRANT se usa para añadir privilegios a un usuario existente.

```sql
GRANT SELECT ON empleados.empleado TO usu03;
```

El siguiente usuario sólo puede conectarse desde un ordenador cuya IP sea '10.28.56.15':

```sql
GRANT USAGE ON *.* TO usu05@10.28.56.15 IDENTIFIED BY 'usu05';
```

usu06 podrá consultar cualquier tabla de la base de datos empleado conectándose desde dos máquinas:

```sql
GRANT SELECT 
ON empleados.* 
TO usu06@'192.168.3.1/192.168.3.3' IDENTIFIED BY 'usu04';
```

El siguiente usuario sólo puede consultar las columnas codemp y nomemp de la tabla empleados desde la máquina donde está el servidor:

```sql
GRANT SELECT(codemp,nomemp) 
ON empleados.empleado
TO usu05@localhost IDENTIFIED BY 'usu05';
```

La sentencia **REVOKE** deniega permisos a un usuario sobre un objeto. A continuación se describe su sintaxis:

```sql
REVOKE tipo_privilegio [(columnas)] [, tipo_privilegio [(columnas)]] ...
ON {nombre_tabla | * | *.* | base_datos.* | base_datos.nombre_tabla}
FROM usuario, [,usuario] ...
```

A continuación se muestran algunos ejemplos:

Si ahora le queremos quitar el permiso de inserción al usuario usu02, por ejemplo sobre la tabla centro, haremos:

```sql
REVOKE insert 
ON empleados.centro 
FROM usu02@"pc316.ieslaencanta.es";

REVOKE ALL PRIVILEGES 
ON *.*
FROM SuperUsu@'%';
```

Otra forma de asignar y eliminar permisos es utilizando las tablas del catálogo de metadatos, es decir, las tablas de la base de datos mysql. Estas tablas, user, db, host, tables_priv y columns_priv, se pueden manipular manualmente con inserts y deletes para otorgar y denegar permisos a nivel de usuario, base de datos, tablas y columnas respectivamente.

## TIPOS DE PERMISOS

En MySQL existen permisos que solo pueden ser asignados a nivel de servidor completo y otros que permite definir a nivel de base de datos.

Los primeros son los llamados permisos de administración e incluye entre otros el permiso para crear usuarios. En la versión 5.1 disponemos de los siguientes permisos de administración:

**CREATE USER**: Permite manipular usuarios y revocar todos sus permisos

**FILE**: Permite trabajar con ficheros externos, cargando o volcando datos.

**PROCESS**: Permite acceder a la lista de procesos

**RELOAD**: Permite entre otros recargar los permisos del servidor para incluir cambios (FLUSH PRIVILEGES).

**REPLICATION CLIENT**: Permite obtener información del sistema de réplica.

**REPLICATION SLAVE**: Permite actualizar el esclavo de una réplica con los cambios del master.

**SHOW DATABASES**: Permite ver las bases de datos del servidor.

**SHUTDOWN**: Permite apagar el servidor con el comando mysqladmin shutdown.

**SUPER**: Permite matar procesos y modificar variables del servidor.

Los segundos actúan a niveles inferiores y son los siguientes:

**ALL**: Da todos los permisos simples excepto GRANT OPTION.

**CREATE**: Permite crear bases de datos y tablas.

**DROP**: Permite eliminar bases de datos, tablas o vistas.

**GRANT OPTION**: Permite asignar los permisos propios a otro usuario.

**EVENT**: Permite crear, eliminar o modificar eventos del programador de tareas de MySQL.

**ALTER**: Permite modificar o renombrar tablas, requiere de los permisos INSERT y CREATE.

**DELETE**: Permite eliminar filas en las tablas.

**INDEX**: Permite añadir o eliminar índices a las tablas, no afecta a la sentencia Create Table que permite de por si crear índices.

**INSERT**: Permite añadir filas a las tablas.

**SELECT**: Permite usar la sentencia SELECT con tablas.

**UPDATE**: Permite modificar filas en las tablas.

**CREATE TEMPORARY TABLES**: Permite usar la clausula Temporary en los Create Table.

**LOCK TABLES…**: Permite bloquear tablas antes al lanzar un SELECT para que no puedan ser modificadas mientras.

**TRIGGER**: Permiso añadido en la versión 5.1.6. Tiene que estar activo para crear o borrar triggers. Tampoco se ejecutarán si no está activo este privilegio. En versiones anteriores como la nuestra, el privilegio que debía estar activo es el de SUPER.

**CREATE VIEW**: Permite crear vistas.

**SHOW VIEW**: Permite ver la definición de una vista.

**ALTER ROUTINE**: Permite modificar o eliminar procedimientos almacenados.

**CREATE ROUTINE**: Permite crear procedimientos almacenados.

**EXECUTE**: Permite ejecutar funciones o procedimientos almacenados.

**USAGE**: Permite únicamente la conexión al gestor.

