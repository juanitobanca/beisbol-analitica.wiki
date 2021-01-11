## Tabla de Contenido
1. [Introducción.](#intro)
2. [Base.](#base)
    1. [Dependencias.](#base-dep)
    2. [Diagrama ER.](#base-erd)
    3. [Procedimientos.](#base-procs)
    4. [Tablas.](#base-tablas)
3. [Expectativa de Carrera.](#rem)
    1. [Dependencias.](#rem-dep)
    2. [Diagrama de Flujo.](#rem-flujo)
    3. [Procedimientos.](#base-procs)
    4. [Tablas.](#rem-tablas)

## <a id="intro"></a>Introducción.
Este documento describe las tablas disponibles en la Base de Datos de Beisbol Analítica así como los procedimientos y vistas que sobre ellas se generen. Su finalidad es ser utilizado como guía para escribir consultas.

## <a id="base"></a>Base.

Las tablas y procedimientos base provienen directamente de StatsApi, son los cimientos de la Base de Datos de Beisbol Analítica. Son utilizadas para realizar cálculos y crear nuevas métricas.

###  <a id="base-dep"></a>Dependencias.

Las tablas y procedimientos base no dependen de ninguna otra tabla dentro de la Base de Datos.

###  <a id="base-erd"></a>Diagrama ER.

El diagrama Entidad Relación de la Base de Datos puede ser encontrado [aquí](https://ibb.co/K28V4RF).

###  <a id="base-tablas"></a>Tablas.
Las tablas utilizadas en la base de datos se listan a continuación. Para una descripción más detallada ir a [aquí](https://github.com/andres-alvarado/beisbol-analitica/wiki/Tablas-de-la-Base-de-Datos).
* **actions**: Contiene el historial de acciones realizadas durante un partido. Incluye sustituciones ofensivas y defensivas, revisión de jugadas, visita del manager a la loma, entre otros.                                                          
* **atbats**: Contiene el historial de apariciones al plato de un partido. Incluye el resultado del atbat, cuenta de outs, strikes y bolas, descripción de jugada, entre otros.                                                     
* **batting_orders**: Contiene el orden al bat de los equipos que se enfrentan en un partido.                                                   
* **fielding_credits**: Contiene el historial de las acciones de los fielders durante un partido. Incluye asistencias, putouts, errores, posición defensiva entre otros.                                               
* **game_player_batting_stats**: Métricas ofensivas de cada bateador/corredor que actuó en un partido.                                     
* **game_player_fielding_stats**: Métricas de fildeo de cada jugador que actuó a la defensiva en un partido.                                       
* **game_player_pitching_stats**: Métricas de pitcheo de cada lanzador que actuó en un partido.                                              
* **game_player_positions**: Posiciones defensivas que tomaron los jugadores a lo largo de un partido.                                            
* **games**: Historial de los partidos recabados por el equipo de Béisbol Analítica. Incluye el resultado del partido, equipos participantes, innings programados, fecha, estadio, entre otros.                                                            
* **pickoffs**: Historial de los pickoffs que se llevaron a cabo en un partido.                                                         
* **pitches**: Historial de todos los picheos que se lanzaron a lo largo de un partido. Incluye cuentas de bateo, coordenadas donde cayó la pelota en el campo, coordenadas donde cruzó el lanzamiento el plato, acción del bateador( swing, no swing ), entre otros.                                                        
* **players**: Todos los jugadores que han participado en algún partido contenido en la Base de Datos. Incluye fecha y lugar de nacimiento, nombre, entre otros.                                                                                             
* **runners**: Historial de movimiento de los corredores a lo largo de un partido.                                                          
* **teams**: Todos los equipo que han participado en algún partido contenido en la Base de Datos. Incluye fecha y lugar de nacimiento, nombre, entre otros.   

###  <a id="base-procs"></a>Procedimientos.
* **actions**: Produce la tabla actions.                                                          
* **atbats**: Produce la tabla atbats.                                                             
* **batting_orders**: Produce la tabla batting_orders.                                                     
* **fielding_credits**: Produce la tabla fielding_credits.                                                   
* **game_player_batting_stats**: Produce la tabla game_player_batting_stats.                                          
* **game_player_fielding_stats**: Produce la tabla game_player_fielding_stats.                                         
* **game_player_pitching_stats**: Produce la tabla game_player_pitching_stats.                                         
* **game_player_positions**: Produce la tabla game_player_positions.                                              
* **games**: Produce la tabla games.                                                              
* **pickoffs**: Produce la tabla pickoffs.                                                           
* **pitches**: Produce la tabla pitches.                                                            
* **players**: Produce la tabla players.                                                                                                 
* **runners** : Produce la tabla runners.                                                           
* **teams**: Produce la tabla teams.  

## <a id="rem"></a>Expectativa de Carrera.

Las Tablas y Procedimientos relacionados a la Expectativa de Carrera calculan la Matriz de Expectativa de Carrera y el Run Value de cada jugada ofensiva. 

###  <a id="rem-dep"></a>Dependencias.

Las tablas y procedimientos relacionados a la Expectativa de Carrera, Run Value dependen de las siguientes tablas:
* games
* runners

###  <a id="rem-flujo"></a>Diagrama de Flujo.

El diagrama de flujo de la tablas de Expectativa de Carrera puede ser encontrado [aquí](https://ibb.co/9pzs1fn).

###  <a id="rem-tablas"></a>Tablas.
* <a id="rem-tbl-rpbp"> **rem_play_by_play**: Contiene el historial movimientos de bateadores y corredores a lo largo de un partido. Posee información como: outs antes y después de una jugada, posición de corredores antes y después de una jugada, carreras antes y después de una jugada y carreras al final del inning.
* <a id="rem-tbl-rem_rem"> **rem_run_expectancy_matrix**: Contiene la expectativa de carrera para las 24 combinaciones *outs-corredores*.
* <a id="rem-tbl-rem_rv"> **rem_run_value**: Contiene el valor ( en términos de carreras ) de los diferentes eventos ofensivos.

###  <a id="rem-procs"></a>Procedimientos.

* **rem_play_by_play**: Produce la tabla [rem_play_by_play](#rem-tbl-rpbp).
* **rem_run_expectancy_matrix**: Produce la tabla [rem_run_expectancy_matrix](#rem-tbl-rem_rem).
* **rem_run_value**: Produce la tabla [rem_run_value](#rem-tbl-rem_rv).

