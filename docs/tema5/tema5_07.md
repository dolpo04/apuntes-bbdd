Podemos deshabilitar las restricciones impuestas por las claves ajenas modificando el valor de la variable `FOREIGN_KEY_CHECKS`. Esta variable se suele manipular momentáneamente durante la realización copias de seguridad de las bases de datos de la siguiente manera:

```sql
SET FOREIGN_KEY_CHECKS=0; -- Deshabilita las FK
SET FOREIGN_KEY_CHECKS=1; -- Las vuelve a habilitar
```

No es recomendable utilizarla sino es estrictamente necesaria porque podríamos dejar datos inconsistentes en la base de datos. Por ejemplo, podríamos deshabilitarla para poder eliminar registros de una tabla que son referenciados por una FK en otra tabla (departamentos a los que hay adscritos empleados) pero entonces, esos empleados seguirían conservando en su clave ajena coddep el código de un departamento que ya no existe:

```sql
SET FOREIGN_KEY_CHECKS=0;

DELETE FROM departamento
WHERE CodDep='ADMZS';

SET FOREIGN_KEY_CHECKS=1;
```

Hemos podido borrar el departamento `ADMZS` pero ahora hay empleados que siguen teniendo dicho departamento en su campo coddep.

En este caso sería más recomendable modificar las restricciones de borrado en la clave ajena definida sobre el campo `coddep` de la tabla empleado.

Con la sentencia `SHOW CREATE TABLE` empleado podemos ver las claves ajenas de la tabla. Así, podemos eliminar la definición de clave ajena y añadir nuevas restricciones:

```sql
ALTER TABLE empleado DROP FOREIGN KEY fk_emp_dep;

ALTER TABLE empleado 
ADD CONSTRAINT fk_emp_dep FOREIGN KEY(coddep) REFERENCES departamento (coddep) ON DELETE SET NULL ON UPDATE CASCADE;
```