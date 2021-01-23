## Tabla de Contenido
1. [Introducción.](#intro)
2. [Instalación desde la Línea de Comandos.](#terminal)
3. [Instalación desde MySQL Workbench.](#workbench)


## <a id="intro"></a>Introducción.
Este documento describe la serie de pasos que un usuario debe seguir a fin de instalar objetos de la Base de Datos(paquetes, funciones y tablas) que se encuentran en versión de prueba y/o desarrollo. La instalación puede llevarse a cabo desde MySQL Workbench o desde una Línea de Comandos(Terminal). Se recomienda que antes de seguir los pasos de esta guía, primero se instalen Github Desktop y el repositorio de código.

## <a id="terminal"></a>Instalación desde la Línea de Comandos.

1. Entrar a MySQL con el usuario `juanito`. Si se esta utilizando el sistema operativo Windows, el comando a utilizar es `mysql.exe`, de lo contrario, si se estan utilizando los sistemas operativos MacOS o Linux, el comando a utilizar es `mysql`:
```
mysql -ujuanito -pbanca
```
2. Ejecutar el comando `source` sobre el archivo que deseas instalar. En caso de que el objeto que se desea instalar ya forme parte de la Base de Datos, este sera eliminado( al igual que sus datos, en caso de ser una tabla ) y posteriormente recreado.
```
source direccionDelArchivo/nombreDelArchivo.sql;
```
3. Repetir el paso 2 para cada archivo u objeto que se desee instalar. 

## <a id="workbench"></a>Instalación desde MySQL Workbench.

1. Abrir MySQL Workbench y conéctate a la Base de Datos.
2. Hacer click en File.
3. Hacer click en Open SQL Script.
4. Dar click en Execute( Relámpago amarillo ). En caso de que el objeto que se desea instalar ya forme parte de la Base de Datos, este sera eliminado( al igual que sus datos, en caso de ser una tabla ) y posteriormente recreado.
5. Repetir los pasos 2 a 4 para cada archivo u objeto que se desee instalar.

Si no ha quedado claro como instalar los objetos desde MySQL Workbench, se pueden seguir los pasos explicados en el siguiente video:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/yIp_6VzH3eM/0.jpg "Instalar Objetos desde MySQL Workbench")](https://www.youtube.com/watch?v=yIp_6VzH3eM)

