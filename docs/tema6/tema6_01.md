# Tema 6: Lenguaje de Manipulación de Datos (DML). Consultas.

## RESULTADOS DE APRENDIZAJE

**RA3:** Consulta la información almacenada en una base de datos empleando asistentes, herramientas gráficas y el lenguaje de manipulación de datos.

## CRITERIOS DE EVALUACIÓN

- **RA3.a.** Se han identificado las herramientas y sentencias para realizar consultas
- **RA3.b.** Se han realizado consultas simples sobre una tabla
- **RA3.c.** Se han realizado consultas sobre el contenido de varias tablas mediante composiciones internas
- **RA3.d.** Se han realizado consultas sobre el contenido de varias tablas mediante composiciones externas
- **RA3.e.** Se han realizado consultas resumen
- **RA3.f.** Se han realizado consultas con subconsultas
- **RA3.g.** Se han realizado consultas que implican múltiples selecciones
- **RA3.h.** Se han aplicado criterios de optimización de consultas

**NÚMERO DE SESIONES:** 35

## INTRODUCCIÓN

En el tema anterior hemos aprendido a manipular los datos almacenados en una base de datos mediante las operaciones básicas del lenguaje DML: insertar nuevos registros (`INSERT`), modificar los existentes (`UPDATE`) y eliminar registros (`DELETE`).

Sin embargo, una base de datos no sirve únicamente para almacenar información, sino que su verdadera utilidad está en la posibilidad de **consultar, recuperar y obtener información a partir de los datos almacenados**.

Imaginemos que trabajamos para una empresa que dispone de una base de datos con información sobre sus clientes, productos, pedidos y empleados. En algún momento necesitaremos responder preguntas como las siguientes:

- ¿Qué clientes residen en una determinada localidad?
- ¿Qué productos tienen un precio superior a 100 €?
- ¿Cuáles son los cinco productos más vendidos?
- ¿Qué clientes han realizado pedidos durante el último mes?
- ¿Cuál es el importe total de las ventas de cada cliente?
- ¿Qué empleados no tienen asignado ningún departamento?

Para responder a estas preguntas utilizaremos la sentencia `SELECT`, que constituye la herramienta fundamental del lenguaje SQL para realizar consultas sobre una base de datos relacional.

A través de este tema aprenderemos a construir consultas SQL de dificultad creciente, comenzando por la recuperación de información de una única tabla y avanzando hacia consultas que permiten combinar información de varias tablas, realizar cálculos, agrupar registros y obtener resultados mediante consultas anidadas.

El objetivo será aprender a **extraer información útil de una base de datos**, utilizando las posibilidades que ofrece SQL para filtrar, ordenar, agrupar y relacionar los datos.

Al finalizar el tema, seremos capaces de formular consultas que permitan resolver necesidades de información habituales en el desarrollo de aplicaciones, una competencia fundamental para cualquier desarrollador de aplicaciones web.
