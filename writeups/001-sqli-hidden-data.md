# SQL injection: retrieval of hidden data

**Fecha:** 04/12/2026
**Plataforma:** PortSwigger Web Security Academy
**Dificultad:** Apprentice

## Objetivo
Mostrar productos de una categoría que están ocultos (marcados como no visibles), abusando de una inyección SQL en el parámetro de categoría de la URL.

## Herramientas
Navegador, observación de la URL. También probé `sqlmap` antes, pero resolví el reto razonando el payload a mano.

## Pasos
1. Exploré la web y noté que al filtrar por categoría la URL hace una petición con `?category=...`.
2. Probé escribir texto cualquiera: devuelve resultado pero no carga bien; al añadir una `'` al final, la página marca error. Eso indica que mi texto entra directo en una consulta SQL (`'texto'`) y la comilla deja una cadena sin cerrar.
3. Con `'--` comento el resto de la consulta y veo el producto oculto de esa categoría.
4. Para ver **todos** los productos de golpe, fuerzo una condición siempre verdadera: `' OR 1=1 --`.

## Evidencia
Payload final en el parámetro de categoría: `'+OR+1=1--`
Resultado: se listan todos los productos, incluidos los marcados como no visibles. Lab resuelto.

## Causa raíz
La aplicación concatena directamente lo que viene en `category` dentro de la consulta SQL, sin separarlo de los datos. Por eso mi `'` rompe la cadena y `OR 1=1` cambia la lógica del `WHERE`.

## Cómo se corrige
Usar **consultas parametrizadas** (prepared statements): el valor de la categoría viaja como dato, nunca como parte del texto SQL. Complementar con validación de entrada y mínimos privilegios en la base de datos.

## Qué aprendí
Entender *por qué* funciona (la comilla cierra la cadena, `--` comenta, `OR 1=1` fuerza TRUE) vale más que copiar el payload. Puedo explicarlo paso a paso sin inferir nada, que es justo lo que me costaba de las respuestas de Google y la IA.
