## Tabla de Contenido
1. [Introducción.](#intro)
2. [Instalación desde la Línea de Comandos.](#terminal)
3. [Instalación desde la Línea de Comandos.](#workbench)


## <a id="intro"></a>Introducción.
Este documento describe la serie de pasos que un usuario debe seguir a fin de instalar objetos de la Base de Datos(veáse paquetes, funciones y tablas) que se encuentran en versión de prueba y/o desarrollo. La instalación puede llevarse a cabo desde MySQL Workbench o desde una Línea de Comandos(Terminal). Recomendamos que antes de seguir esta guía, primero se instale Github Desktop y se instale el repositorio de Beisbol-Analitica.

## <a id="terminal"></a>Instalación desde la Línea de Comandos.

1. Entra a MySQL con el usuario `juanito`. Recuerda que si usas Windows, el comando a utilizar es `mysql.exe` y si utilizas Linux, el comando a utilizar es `mysql`:
```
mysql -ujuanito -pbanca
```
2. Ejecuta el comando `source` sobre el archivo que deseas instalar. Recuerda que cada archivo contiene únicamente un objeto de Base de Datos, por lo que tendrás que repetir este paso por cada archivo u objeto que desees instalar:
```
source direccionDelArchivo/nombreDelArchivo.sql;
```

## <a id="workbench"></a>Instalación desde MySQL Workbench.

1. Abre MySQL Workbench y conéctate a la Base de Datos.
2. Haz click en File.
3. Haz click en Open SQL Script.
4. Da click en Execute( Relámpago amarillo ).
5. Repite los pasos 1 a 5 para cada archivo u objeto que desees instalar.

Si no te ha quedado claro como instalar los objetos desde MySQL Workbench, te invitamos a seguir los pasos que se explican en el siguiente video:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/yIp_6VzH3eM/0.jpg "Instalar Objetos desde MySQL Workbench")](https://www.youtube.com/watch?v=yIp_6VzH3eM)

