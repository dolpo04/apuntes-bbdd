Para crear cuentas de usuario que permitan a los usuarios acceder a ciertos objetos con un nivel determinado de privilegios podemos hacer uso del comando CREATE USER:

## SINTAXIS

```sql
CREATE USER nombre_usuario IDENTIFIED BY 'password' [opciones];
```

Esta sencilla sentencia crea una cuenta de usuario que permite la autentificación de un usuario en el SGBD a través de las password definida mediante la opción `IDENTIFIED BY`.

Una vez se ha creado el usuario, no tiene a priori ningún permiso (a parte del de conectarse). Por lo tanto, habrá que permitirle acceder a determinados objetos en función de sus necesidades.

Cuando creamos un nuevo usuario en MySQL, este queda identificado por su nombre de usuario mas el nombre o IP del ordenador desde el cual hemos dicho que accederá (podemos utilizar el carácter comodín '%' para representar varios ordenadores). La sintaxis es:

`usuario@ordenador`

Ejemplos de usuarios:

```sql
pepito
pepito@'%'
pepito@localhost
pepito@'192.168.0.%'
pepito@'%.midominio.org'
```

Por ejemplo, el usuario 'pepito@localhost' se considera diferente del usuario 'pepito@192.168.0.%', aunque tengan el mismo nombre 'pepito', y por lo tanto pueden tener permisos diferentes.

**Ejemplos:**

```sql
CREATE USER Pepito IDENTIFIED BY 'Griyo';

CREATE USER Anonimo@localhost;

CREATE USER Alumno@'192.168.0.%' IDENTIFIED BY 'Alumno';

```

## Renombrar un Usuario

```sql
RENAME USER viejo_usuario TO nuevo_usuario [, viejo_usuario TO nuevo_usuario]... 
```

**Ejemplo:**

```sql
RENAME USER Pepito TO Pepito@127.0.0.1;
```

## Cambiar la Contraseña de un Usuario

```sql
SET PASSWORD FOR usuario = password ('contraseña');
```

En MySQL la función password() desde su verión 8 se haria de la siguiente manera:

```sql
ALTER USER user IDENTIFIED BY 'auth_string';
```


**Ejemplo:**

```sql
SET PASSWORD FOR Pepito@127.0.0.1 = 'Grillo';

UPDATE mysql.user
SET Password = PASSWORD('Grillo') 
WHERE USER = 'Pepito' AND Host = 'localhost';
```

## Modificar un Usuario

Tendríamos que hacerlo en la tabla mysql.user del servidor.

```sql
UPDATE mysql.user
SET host='%',user='PepitoGrillo'
WHERE USER='Pepito';
```

## Eliminar un Usuario

```sql
DROP USER nombre_usuario [, usuario] ... ;

```

**Ejemplo**

```sql
DROP USER Anonimo@localhost;
```