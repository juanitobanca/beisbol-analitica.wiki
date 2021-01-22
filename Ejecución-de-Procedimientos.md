## Tabla de Contenido
1. [Introducción.](#intro)
2. [El Comando `call`.](#call)
3. [Ejecutando Paquetes desde la Terminal.](#terminal)
4. [Ejecutando Paquetes desde MySQL Workbench.](#workbench)


## <a id="intro"></a>Introducción.
Este documento describe la serie de pasos que un usuario debe seguir a fin de ejecutar los distintos procedimientos que forman parte de la repositorio de Béisbol Analítica. Se recomienda que antes de seguir los pasos de esta guía, primero se instalen los paquetes que se desean instalar. 


## <a id="terminal"></a>El Comando `call`.

El comando `call` ejecuta un procedimiento instalado previamente. Para encontrar ejemplos de cómo ejecutar cierto paquete, revisa los llamados que hace el [procedimiento maestro](https://github.com/andres-alvarado/beisbol-analitica/blob/main/data/commons/procedimientos/master_procedure.sql) al paquete que deseas invocar. Te recordamos que en el repositorio existen procedimientos que cambian su comportamiento de acuerdo con la información que se les envía desde la instrucción `call` por lo cual, si tienes alguna duda de como funciona el procedimiento, primero debes revisar su código.

## <a id="call"></a>Ejecutando Paquetes desde la Terminal.

1. Entra a MySQL con el usuario `juanito`. Recuerda que si usas Windows, el comando a utilizar es `mysql.exe` y si utilizas Linux, el comando a utilizar es `mysql`:
```
mysql -ujuanito -pbanca
```
2. Utiliza la Base de Datos `baseball`:
```
USE baseball;
```
3. Ejecuta el comando `call` para el procedimiento que desees.:
```
CALL rem_run_expectancy_matrix( 'majorLeagueId,seasonId,venueId', 0, 0, @insert_stmt );
```

## <a id="workbench"></a>Ejecutando Paquetes desde MySQL Workbench.

1. Abre MySQL Workbench y conéctate a la Base de Datos.
2. Escribe el comando `call` para el procedimiento que desees:
```
CALL rem_run_expectancy_matrix( 'majorLeagueId,seasonId,venueId', 0, 0, @insert_stmt );
```
3. Da click en Execute( Relámpago amarillo ).