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
Este documento describe las tablas que existen dentro de la Base de Datos. Este archivo debe ser utilizado como guía para escribir consultas.

## <a id="base"></a>Base.

Las tablas y procedimientos base, como su nombre lo dice, son los cimientos de la Base de Datos. Son utilizadas a lo largo de toda la Base de Datos para realizar cálculos y crear nuevas métricas. Provienen directamente de StatsApi.

###  <a id="base-dep"></a>Dependencias.

Las tablas y procedimientos base no dependen de ninguna otra tabla dentro de la Base de Datos.

###  <a id="base-erd"></a>Diagrama ER.

El diagrama Entidad Relación de la Base de Datos puede ser encontrado [aquí](https://ibb.co/K28V4RF).

###  <a id="base-tablas"></a>Tablas.
* actions                                                          
* atbats                                                           
* batting_orders                                                   
* fielding_credits                                                 
* game_batting_orders                                              
* game_player_batting_stats                                        
* game_player_fielding_stats                                       
* game_player_pitching_stats                                       
* game_player_positions                                            
* games                                                            
* pickoffs                                                         
* pitches                                                          
* players                                                          
* rem_event_run_value                                              
* rem_play_by_play                                                 
* rem_run_expectancy_matrix                                        
* runners                                                          
* teams    

###  <a id="base-procs"></a>Procedimientos.
* actions                                                          
* atbats                                                           
* batting_orders                                                   
* fielding_credits                                                 
* game_batting_orders                                              
* game_player_batting_stats                                        
* game_player_fielding_stats                                       
* game_player_pitching_stats                                       
* game_player_positions                                            
* games                                                            
* pickoffs                                                         
* pitches                                                          
* players                                                          
* rem_event_run_value                                              
* rem_play_by_play                                                 
* rem_run_expectancy_matrix                                        
* runners                                                          
* teams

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

* [rem_play_by_play](https://github.com/andres-alvarado/beisbol-analitica/blob/main/data/run_expectancy/rem_play_by_play.sql): Produce la tabla [rem_play_by_play](#rem-tbl-rpbp).
* [rem_run_expectancy_matrix](https://github.com/andres-alvarado/beisbol-analitica/blob/main/data/run_expectancy/rem_run_expectancy_matrix.sql): Produce la tabla [rem_run_expectancy_matrix](#rem-tbl-rem_rem).
* [rem_run_value](https://github.com/andres-alvarado/beisbol-analitica/blob/main/data/run_expectancy/rem_run_value.sql): Produce la tabla [rem_run_value](#rem-tbl-rem_rv).

