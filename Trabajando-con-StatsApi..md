## Tabla de Contenido
1. [Introducción.](#intro)
2. [Ligas](#ligas)
3. [Standings](#standings)
4. [Líderes](#líderes)


## <a id="intro"></a>Introducción.
Este documento describe la serie de pasos que un usuario debe seguir a fin de poder ejecutar llamadas a StatsApi.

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
    * leagueId
* Argumentos Opcionales:
    * season
    * standingsTypes
    * date
    * hydrate
    * fields

Ejemplos de llamados utilizando PHP:
```
#! /usr/local/bin/php

<?php

$response = file_get_contents("http://statsapi.mlb.com/api/v1/standings?leagueId=131");
$data = json_decode($response);

var_dump($data->records);

?>
```


## <a id="lideres"></a>Líderes.

Para obtener a los líderes en algunas mêtricas se debe hacer un llamado al endpoint `stats_leaders`.
* Argumentos Requeridos:
    * leaderCategories
* Argumentos Opcionales:
    * leaderCategories
    * playerPool
    * leaderGameTypes
    * statGroup
    * season
    * leagueId
    * sportId
    * hydrate
    * limit
    * fields
    * statType

Ejemplos de llamados utilizando PHP.
Bateo:
```
#! /usr/local/bin/php

<?php
$response = file_get_contents("https://statsapi.mlb.com/api/v1/stats/leaders?leagueId=132&leaderCategories=battingAverage,sluggingPercentage,onBasePercentage&leaderGameTypes=R&statGroup=hitting&season=2020&hydrate=person&limit=5");
$data = json_decode($response);

var_dump($data->records);

?>
```

Pitcheo:
```
#! /usr/local/bin/php

<?php
$response = file_get_contents("https://statsapi.mlb.com/api/v1/stats/leaders?leagueId=132&leaderCategories=wins,losses&leaderGameTypes=R&statGroup=pitching&season=2020&hydrate=person&limit=5");
$data = json_decode($response);

var_dump($data->records);

?>
```