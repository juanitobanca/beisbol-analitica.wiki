## Tabla de Contenido
1. [Introducción.](#intro)
2. [Instalación desde la Línea de Comandos.](#instalacion)

## <a id="intro"></a>Introducción.
Este documento describe la serie de pasos que un usuario debe seguir a fin de instalar objetos de la Base de Datos( veáse paquetes, funciones y tablas ) que se encuentran en versión de prueba y/o desarrollo. La instalación puede llevarse a cabo desde MySQL Workbench o desde una Línea de Comandos( Terminal ).

## <a id="instalacion"></a>Instalación desde la Línea de Comandos.

1. Entra a MySQL con el usuario `juanito`. Recuerda que si usas Windows, el comando a utilizar es `mysql.exe` y si utilizas Linux, el comando a utilizar es `mysql`:
```
mysql -ujuanito -pbanca
```
2. Ejecuta el comando `source` sobre el archivo que deseas instalar. Recuerda que cada archivo contiene únicamente un objeto de Base de Datos, por lo que tendrás que repetir este paso por cada archivo que desees instalar:
```
source direccionDelArchivo/nombreDelArchivo.sql;
```


## <a id="instalacion"></a>Instalación desde MySQL Workbench.


