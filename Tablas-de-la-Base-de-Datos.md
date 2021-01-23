## Introducción
La siguiente guía contiene información sobre las tablas dentro de la Base de Datos, con sus columnas, llaves primarias e índices. Contiene también información de las vistas que se generen sobre las tablas base, sus columnas y las consultas o queries que las producen. Como referencia:
* **Tablas**: son la unidad básica de almacenamiento, los datos se almacenan en filas y columnas.
* **Vistas**: son representaciones lógicas de una tabla o combinación de tablas. Una vista es una consulta almacenada que toma sus datos de las tablas en las cuales se basa.

## Tablas

### actions
Esta tabla contiene el *historial de acciones realizadas durante un partido*. Incluye sustituciones ofensivas y defensivas, revisión de jugadas, visita del manager a la loma, entre otros.

#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Llave Primaria
| Nombre      | Columna    | Not-null  | Comentarios            |
| ----------- | :--------- | --------- | ---------------------- |
| game        | gamePk     |           | ID del partido.|
| game        | atBatIndex |           | ID del atBat ocurrido en un partido.|

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     | 10       |           | ID del partido.                     |
| inning         | int     | 10       |           | Inning.                       |
| halfInning     | varchar | 15       |           | Parte del inning: top o bottom.                       |
| pitchingTeamId | int     | 10       |           | ID del equipo a la defensiva.                        |
| battingTeamId  | int     | 10       |           | ID del equipo a la ofensiva.                            |
| atBatIndex     | int     | 10       |           | ID del atBat.                      |
| playIndex      | int     | 10       |           | ID de la jugada dentro del atBat.                       |
| playerId       | int     | 10       |           | ID del jugador que realizó la acción.                       |
| endOuts        | int     | 10       |           | Número de Outs en el inning al terminar la acción.                       |
| endBalls       | int     | 10       |           | Número de Bolas en el atBat al terminar la acción.                       |
| endStrikes     | int     | 10       |           | Número de Strikes en el atBat al terminar la acción.                        |
| hasReview      | tinyint | 3        |           | Verdadero o Falso: La acción estuva sujeta a revisión.                       |
| isScoringPlay  | tinyint | 3        |           | Verdadero o Falso: Se anotaron carreras en el desarrollo de la acción.                          |
| awayScore      | int     | 10       |           | Puntaje del equipo visitante al terminar la acción.                       |
| homeScore      | int     | 10       |           | Puntaje del equipo de casa al terminar la acción.                         |
| event          | varchar | 50       |           | Tipo de acción.                       |
| eventType      | varchar | 50       |           | Tipo de acción.                       |
| battingOrder   | int     | 10       |           | Por confirmar.                       |
| positionAbbrev | varchar | 10       |           | Por confirmar.                     |
| injuryType     | varchar | 50       |           | En caso de que la acción sea una lesión, tipo de lesión.                    |
| description    | varchar | 700      |           | Descripción de la acción.                       |

---
### atbats
Contiene el historial de apariciones al plato de un partido. Incluye el resultado del atbat, cuenta de outs, strikes y bolas, descripción de jugada, entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     | 10       | Yes       | ID del partido.                     |
| inning         | int     | 10       |           | Inning.                       |
| halfInning     | varchar | 15       |           | Parte del inning: top o bottom.                       |
| atBatIndex     | int     | 10       | Yes       | ID del atBat.                        |
| battingTeamId  | int     | 10       |           | ID del equipo a la ofensiva.                        |
| pitchingTeamId | int     | 10       |           | ID del equipo a la defensiva.                       |
| startOuts      | int     | 10       |           | Número de Outs en el inning al iniciar la aparición al plato.                        |
| endOuts        | int     | 10       |           | Número de Outs en el inning al terminar la aparición al plato.                        |
| endBalls       | int     | 10       |           | Número de Bolas al terminar el atBat.                      |
| endStrikes     | int     | 10       |           | Número de Strikes al terminar el atBat.                         |
| batterId       | int     | 10       |           | ID del bateador.                       |
| pitcherId      | int     | 10       |           | ID del lanzador.                       |
| hasOut         | tinyint | 3        |           | Por confirmar.                       |
| hasReview      | tinyint | 3        |           | Verdadero o Falso: La jugada desencadenada de la aparición al plato estuvo sujeta a revisión.                       |
| isScoringPlay  | tinyint | 3        |           | Verdadero o Falso: Se anotaron carreras en la jugada desencadenada de la aparición al plato.
| rbi            | int     | 10       |           | Carreras empujadas por el bateador.                       |
| awayScore      | int     | 10       |           | Por confirmar.                       |
| homeScore      | int     | 10       |           | Por confirmar.                        |
| event          | varchar | 100      |           | Resultado del atBat.                       |
| eventType      | varchar | 100      |           | Resultado del atBat.                        |
| batSide        | varchar | 1        |           | Lateralidad del bateador.                       |
| pitchHand      | varchar | 1        |           | Lateralidad del lanzador.                       |
| description    | varchar | 700      |           | Descripción de la jugada desencadenada de la aparición al plato.                       |

---
### batting_orders
Contiene el orden al bat de los equipos que se enfrentan en un partido.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           | ID del partido.                       |
| teamId         | int     |          |           | ID del equipo.                       |
| playerId       | int     |          |           | ID del jugador.                       |
| battingOrder   | int     |          |           | Posición del jugador en el órden al bat.                       |

---
### fielding_credits
Contiene el historial de las acciones de los fielders durante un partido. Incluye asistencias, putouts, errores, posición defensiva entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           | ID del partido.                        |
| atBatIndex     | int     |          |           | ID del atBat.                       |
| playerId       | int     |          |           | ID del jugador defensivo.                       |
| positionAbbrev | varchar | 10       |           | Posición del jugador defensivo.                       |
| credit         | varchar | 30       |           | Tipo de acción realizada por el jugador defensivo: error, putout, asistencias, etc.                       |

---
### game_player_batting_stats
Métricas ofensivas de cada bateador/corredor que actuó en un partido.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           | ID del partido.                        |
| teamId         | int     |          |           | ID del equipo.                       |
| teamType       | varchar | 10       |           | Tipo de Equipo: home o away.                       |
| playerId       | int     |          |           | ID del jugador.                       |
| atBats         | int     |          |           |                        |
| walks          | int     |          |           |                        |
| catchersInterference |int|          |           |                        |
| caughtStealing | int     |          |           |                        |
| doubles        | int     |          |           |                        |
| flyOuts        | int     |          |           |                        |
| groundIntoDoublePlay |int|          |           |                        |
| groundIntoTriplePlay |int|          |           |                        |
| groundOuts     | int     |          |           |                        |
| hitByPitch     | int     |          |           |                        |
| hits           | int     |          |           |                        |
| homeRuns       | int     |          |           |                        |
| intentionalWalks | int   |          |           |                        |
| leftOnBase     | int     |          |           |                        |
| pickoffs       | int     |          |           |                        |
| plateAppearances | int   |          |           |                        |
| rbi            | int     |          |           |                        |
| runs           | int     |          |           |                        |
| sacBunts       | int     |          |           |                        |
| sacFlies       | int     |          |           |                        |
| singles        | int     |          |           |                        |
| stolenBases    | int     |          |           |                        |
| strikeOuts     | int     |          |           |                        |
| totalBases     | int     |          |           |                        |
| triples        | int     |          |           |                        |
| unintentionalWalks | int |          |           |                        |

---
### game_player_fielding_stats
Métricas de fildeo de cada jugador que actuó a la defensiva en un partido.
Métricas ofensivas de cada bateador/corredor que actuó en un partido.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
gamePk           | int     |          |           |                        |
teamId           | int     |          |           |                        |
teamType         | varchar | 10       |           |                        |
playerId         | int     |          |           |                        |
assists          | int     |          |           |                        |
caughtStealing   | int     |          |           |                        |
chances          | int     |          |           |                        |
errors           | int     |          |           |                        |
passedBall       | int     |          |           |                        |
pickoffs         | int     |          |           |                        |
putOuts          | int     |          |           |                        |
stolenBases      | int     |          |           |                        |

---
### game_player_pitching_stats
Métricas de pitcheo de cada lanzador que actuó en un partido.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           |                        |
| teamId         | int     |          |           |                        |
| teamType       | varchar | 10       |           |                        |
| playerId       | int     |          |           |                        |
| airOuts        | int     |          |           |                        |
| atBats         | int     |          |           |                        |
| balls          | int     |          |           |                        |
| walks          | int     |          |           |                        |
| battersFaced   | int     |          |           |                        |
| blownSaves     | int     |          |           |                        |
| catchersInterference|int |          |           |                        |
| caughtStealing | int     |          |           |                        |
| completeGames  | int     |          |           |                        |
| doubles        | int     |          |           |                        |
| earnedRuns     | int     |          |           |                        |
| gamesFinished  | int     |          |           |                        |
| gamesPitched   | int     |          |           |                        |
| gamesPlayed    | int     |          |           |                        |
| gamesStarted   | int     |          |           |                        |
| groundOuts     | int     |          |           |                        |
| hitBatsmen     | int     |          |           |                        |
| hits           | int     |          |           |                        |
| holds          | int     |          |           |                        |
| homeRuns       | int     |          |           |                        |
| inheritedRunners | int   |          |           |                        |
| inheritedRunnersScored | int |      |           |                        |
| intentionalWalks | int   |          |           |                        |
| losses         | int     |          |           |                        |
| numberOfPitches| int     |          |           |                        |
| outs           | int     |          |           |                        |
| pickoffs       | int     |          |           |                        |
| pitchesThrown  | int     |          |           |                        |
| plateAppearances| int    |          |           |                        |
| rbi            | int     |          |           |                        |
| runs           | int     |          |           |                        |
| sacBunts       | int     |          |           |                        |
| sacFlies       | int     |          |           |                        |
| saveOpportunities| int   |          |           |                        |
| saves          | int     |          |           |                        |
| singles        | int     |          |           |                        |
| shutouts       | int     |          |           |                        |
| stolenBases    | int     |          |           |                        |
| strikeOuts     | int     |          |           |                        |
| strikes        | int     |          |           |                        |
| triples        | int     |          |           |                        |
| unintentionalWalks | int |          |           |                        |
| wildPitches    | int     |          |           |                        |
| wins           | int     |          |           |                        |

---
### game_player_positions
Posiciones defensivas que tomaron los jugadores a lo largo de un partido.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           |                        |
| teamId         | int     |          |           |                        |
| teamType       | varchar | 10       |           |                        |
| playerId       | int     |          |           |                        |
| positionAbbrev | varchar | 10       |           |                        |

---
### games
Historial de los partidos recabados por el equipo de Béisbol Analítica. Incluye el resultado del partido, equipos participantes, innings programados, fecha, estadio, entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           |                        |
| gameType       | varchar | 10       |           |                        |
| gameType2      | varchar | 10       |           |                        |
| seasonId       | varchar | 20       |           |                        |
| gameDate       | date    |          |           |                        |
| isTie          | tinyint | 1        |           |                        |
| gameNumber     | int     |          |           |                        |
| majorLeague    | varchar | 20       |           |                        |
| majorLeagueId  | int     |          |           |                        |
| doubleHeader   | varchar | 10       |           |                        |
| dayNight       | varchar | 10       |           |                        |
| scheduledInnings| int    |          |           |                        |
| gamesInSeries  | int     |          |           |                        |
| seriesDescription | varchar | 30    |           |                        |
| ifNecessaryDescription| varchar| 30 |           |                        |
| gameId         | varchar | 30       |           |                        |
| abstractGameState | varchar | 30    |           |                        |
| codedGameState | varchar | 30       |           |                        |
| detailedState  | varchar | 30       |           |                        |
| awayWins       | int     |          |           |                        |
| awayLosses     | int     |          |           |                        |
| awayPct        | double  |          |           |                        |
| awayScore      | int     |          |           |                        |
| awayTeamId     | int     |          |           |                        |
| awayIsWinner   | tinyint | 1        |           |                        |
| homeWins       | int     |          |           |                        |
| homeLosses     | int     |          |           |                        |
| homePct        | double  |          |           |                        |
| homeScore      | int     |          |           |                        |
| homeTeamId     | int     |          |           |                        |
| homeIsWinner   | tinyint | 1        |           |                        |
| venueId        | int     |          |           |                        |
| homeTeamName   | varchar | 100      |           |                        |
| awayTeamName   | varchar | 100      |           |                        |
| venueName      | varchar | 100      |           |                        |

---
### pickoffs
Historial de los pickoffs que se llevaron a cabo en un partido.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           |                        |
| atBatIndex     | int     |          |           |                        |
| playIndex      | int     |          |           |                        |
| outs           | int     |          |           |                        |
| balls          | int     |          |           |                        |
| strikes        | int     |          |           |                        |
| fromCatcher    | varchar | 1        |           |                        |
| hasReview      | varchar | 1        |           |                        |
| baseCode       | int     |          |           |                        |

---
### pitches
Historial de todos los picheos que se lanzaron a lo largo de un partido. Incluye cuentas de bateo, coordenadas donde cayó la pelota en el campo, coordenadas donde cruzó el lanzamiento el plato, acción del bateador( swing, no swing ), entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk	 | int	   | 10       |           |                        |
| atBatIndex	 | int	   | 10       |           |                        |
playIndex	 | int	   | 10       |           |                        |
inning	         | int	   | 10       |           |                        |
halfInning	 | varchar | 15	      |           |                        |
battingTeamId	 | int	   | 10       |           |                        |
pitchingTeamId	 | int	   | 10       |           |                        |
batterId	 | int	   | 10       |           |                        |
pitcherId	 | int	   | 10       |           |                        |
pitchNumber	 | int	   | 10       |           |                        |
startBalls	 | int	   | 10       |           |                        |
startStrikes	 | int	   | 10       |           |                        |
endBalls	 | int	   | 10       |           |                        |
endStrikes	 | int	   | 10       |           |                        |
callCode         | varchar | 2        |           |                        |
callDescription	 | varchar | 50       |           |                        |
callDescription2 | varchar | 50       |           |                        |
code	         | varchar | 2        |           |                        |
isInPlay	 | tinyint | 3        |           |                        |
isStrike	 | tinyint | 3        |           |                        |
isBall	         | tinyint | 3        |           |                        |
typeCode	 | varchar | 100      |           |                        |
typeDescription	 | varchar | 100      |           |                        |
hasReview	 | tinyint | 3        |           |                        |
runnerGoing	 | tinyint | 3        |           |                        |
strikeZoneTop	 | double  | 22       |           |                        |
strikeZoneBottom | double  | 22       |           |                        |
x	         | double  | 22       |           |                        |
y	         | double  | 22       |           |                        |
x0	         | double  | 22       |           |                        |
y0	         | double  | 22       |           |                        |
trajectory	 | varchar | 100      |           |                        |
hardness	 | varchar | 100      |           |                        |
location	 | int	   | 10       |           |                        |
coordX	         | double  | 22       |           |                        |
coordY	         | double  | 22       |           |                        |

---
### players
Todos los jugadores que han participado en algún partido contenido en la Base de Datos. Incluye fecha y lugar de nacimiento, nombre, entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| playerId	 | int	   | 10       |           |                        |
| firstName	 | varchar | 100      |           |                        |
| lastName	 | varchar | 100      |           |                        |
| birthDate	 | varchar | 100      |           |                        |
| birthCity	 | varchar | 100      |           |                        |
| birthStateProvince| varchar | 100   |           |                        |
| birthCountry	 | varchar | 100      |           |                        |
| strikeZoneTop	 | double | 22        |           |                        |
| strikeZoneBottom| double | 22       |           |                        |
| positionAbbrev | varchar | 10       |           |                        |
| batSide	 | varchar | 10       |           |                        |
| pitchHand	 | varchar | 10       |           |                        |

---
### runners
Historial de movimiento de los corredores a lo largo de un partido.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk	 | int	   | 10       |           |                        |
| inning	 | int	   | 10       |           |                        |
| halfInning	 | varchar | 15       |           |                        |
| pitchingTeamId | int	   | 10       |           |                        |
| battingTeamId	 | int	   | 10       |           |                        |
| atBatIndex	 | int	   | 10       |           |                        |
| playIndex	 | int	   | 10       |           |                        |
| event	         | varchar | 100      |           |                        |	
| eventType	 | varchar | 100      |           |                        |	
| isScoringPlay	 | tinyint | 3        |           |                        |
| movementReason | varchar | 100      |           |                        |	
| rbi	         | tinyint | 3        |           |                        |
| responsiblePitcherId|int | 10       |           |                        |
| runnerId	 | int	   | 10       |           |                        |
| start	         | varchar | 10       |           |                        |
| end	         | varchar | 10       |           |                        |
| isOut	         | tinyint | 3        |           |                        |
| outBase	 | varchar | 10       |           |                        |
| outNumber	 | int	   | 10       |           |                        |
| earned	 | tinyint | 3        |           |                        |
|teamUnearned	 | tinyint | 3        |           |                        |

---
### teams
Todos los equipo que han participado en algún partido contenido en la Base de Datos. Incluye fecha y lugar de nacimiento, nombre, entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| leagueId	| varchar  | 10       |           |                        |
| divisionId	| int	   | 10       |           |                        |
| seasonId	| varchar  | 20       |           |                        |
| teamId	| int	   | 10       |           |                        |
| venueId	| int	   | 10       |           |                        |
| teamAbbreviation|varchar | 10       |           |                        |
| teamCode	| varchar  | 10       |           |                        |
| teamShortName	| varchar  | 100      |           |                        |
| teamFullName	| varchar  | 100      |           |                        |
| teamName	| varchar  | 100      |           |                        |
| leagueName	| varchar  | 100      |           |                        |
| venueName	| varchar  | 100      |           |                        |
| locationName	| varchar  | 100      |           |                        |


## Vistas
