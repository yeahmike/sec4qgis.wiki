# Mejoras previstas (Roadmap)

A continuación se relacionan algunos de los hitos más significativos de la hoja de ruta (Roadmap), así como su porcentaje aproximado de desarrollo:

* [90%] Importar y exportar construcciones y cultivos en formato GML INSPIRE, para poder aportar sus coordenadas en soporte electrónico. 
* [100%] Descargar la cartografía catastral directamente a QGIS.

Como se puede ver, no tienen fecha prevista porque se irán implementado conforme sea posible, pero los que aparecen al principio de la lista _probablemente_ se acometerán antes. 

# Historial de cambios (Changelog)

## v1.0.5 (2017-11-06)
+ Corregidos varios fallos en el manejo de ficheros y archivos en GNU/Linux.

## v1.0.4 (2017-10-12)
+ Actualizada importación y exportación de GML para aceptar y generar ficheros en formato GML INSPIRE de parcela catastral en sus versiones 3 y 4.

## v1.0.3 (2016-09-07)
+ Se modifica el fichero `metadata` para soslayar un fallo de QGIS presente en la versión 2.16 y posteriores.

## v1.0.2 (2016-08-30)
+ Quitados los mensajes encadenados de error crítico de importación (resultaba confuso, y con el primero es suficiente).
+ Corregido fallo de exportación que no marcaba como defectuosas las parcelas ya existentes en Catastro con identificador blanco o nulo.

## v1.0.1 (2016-08-26)
+ Se vacía el temporal del complemento cada vez que se arranca QGIS.
+ Si se sobrescribe un proyecto, se vacía el directorio de capas del proyecto.
+ Se corrigen algunos fallos menores del interfaz.

## v1.0.0 (2016-08-24)
+ Se libera la primera versión de SEC4QGIS.

## v1.0.0-Alpha (2016-06-30)
Comienza el desarrollo del complemento.