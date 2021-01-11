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
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           |                        |
| inning         | int     |          |           |                        |
| halfInning     | varchar | 15       |           |                        |
| pitchingTeamId | int     |          |           |                        |
| battingTeamId  | int     |          |           |                        |
| atBatIndex     | int     |          |           |                        |
| playIndex      | int     |          |           |                        |
| playerId       | int     |          |           |                        |
| startOuts      | int     |          |           |                        |
| endOuts        | int     |          |           |                        |
| startBalls     | int     |          |           |                        |
| startStrikes   | int     |          |           |                        |
| endBalls       | int     |          |           |                        |
| endStrikes     | int     |          |           |                        |
| hasReview      | tinyint | 1        |           |                        |
| isScoringPlay  | tinyint | 1        |           |                        |
| runsInPlay     | tinyint | 1        |           |                        |
| awayScore      | int     |          |           |                        |
| homeScore      | int     |          |           |                        |
| event          | varchar | 50       |           |                        |
| eventType      | varchar | 50       |           |                        |
| battingOrder   | int     |          |           |                        |
| positionAbbrev | varchar | 10       |           |                        |
| injuryType     | varchar | 50       |           |                        |
| description    | varchar | 700      |           |                        |

---
### atbats
Contiene el historial de apariciones al plato de un partido. Incluye el resultado del atbat, cuenta de outs, strikes y bolas, descripción de jugada, entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           |                        |
| inning         | int     |          |           |                        | 
| halfInning     | varchar | 15       |           |                        |
| atBatIndex     | int     |          |           |                        |
| battingTeamId  | int     |          |           |                        |
| pitchingTeamId | int     |          |           |                        |
| startOuts      | int     |          |           |                        |
| endOuts        | int     |          |           |                        |
| endBalls       | int     |          |           |                        |
| endStrikes     | int     |          |           |                        |
| batterId       | int     |          |           |                        |
| pitcherId      | int     |          |           |                        |
| hasOut         | tinyint | 1        |           |                        |
| hasReview      | tinyint | 1        |           |                        |
| isScoringPlay  | tinyint | 1        |           |                        |
| rbi            | int     |          |           |                        |
| awayScore      | int     |          |           |                        |
| homeScore      | int     |          |           |                        |
| event          | varchar | 100      |           |                        |
| eventType      | varchar | 100      |           |                        |
| batSide        | varchar | 1        |           |                        |
| pitchHand      | varchar | 1        |           |                        |
| description    | varchar | 700      |           |                        |

---
### batting_orders
Contiene el orden al bat de los equipos que se enfrentan en un partido.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           |                        |
| teamId         | int     |          |           |                        |
| playerId       | int     |          |           |                        |
| battingOrder   | int     |          |           |                        |

---
### fielding_credits
Contiene el historial de las acciones de los fielders durante un partido. Incluye asistencias, putouts, errores, posición defensiva entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |
| gamePk         | int     |          |           |                        |
| atBatIndex     | int     |          |           |                        |
| playerId       | int     |          |           |                        |
| positionAbbrev | varchar | 10       |           |                        |
| credit         | varchar | 30       |           |                        |

---
### game_player_batting_stats
Métricas ofensivas de cada bateador/corredor que actuó en un partido.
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

---
### pitches
Historial de todos los picheos que se lanzaron a lo largo de un partido. Incluye cuentas de bateo, coordenadas donde cayó la pelota en el campo, coordenadas donde cruzó el lanzamiento el plato, acción del bateador( swing, no swing ), entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |

---
### players
Todos los jugadores que han participado en algún partido contenido en la Base de Datos. Incluye fecha y lugar de nacimiento, nombre, entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |

---
### runners
Historial de movimiento de los corredores a lo largo de un partido.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |

---
### teams
Todos los equipo que han participado en algún partido contenido en la Base de Datos. Incluye fecha y lugar de nacimiento, nombre, entre otros.
#### Detalles
* Schema: Baseball
* Tipo de Objeto: Tabla

#### Columnas
| Nombre         | Dato    | Longitud | Not-null  | Comentarios            |
| -------------- | :------ | -------- | --------- | ---------------------- |


## Vistas
