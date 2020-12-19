## Tabla de Contenido
1. [Introducción.](#intro)
2. [Ligas](#ligas)
3. [Standings](#standings)

## <a id="intro"></a>Introducción.
Este documento describe la serie de pasos que un usuario debe seguir a fin de poder ejecutar llamadas a StatsApi

## <a id="ligas"></a>Ligas.

Estas son los identificadores de las ligas LatinoAmericanas para las cuales puedes obtener datos a traves de StatsApi:
* MLB: 1
* LMB: 125 
* LIDOM: 131 
* LMP: 132 
* LBPRC: 133
* LVBP: 135 

## <a id="standings"></a>Standings.

Para obtener los standings, se debe hacer un llamado al endpoint `standings`.
* Argumentos Requeridos:
    * season
    * standingsTypes
    * date
    * hydrate
    * fields
* Argumentos Opcionales:


