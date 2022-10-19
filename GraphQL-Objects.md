# API Objects

The only endpoint the Invictus allows is `/graphql/` (i.e: `https://hostedinvictusurl:invictus_port/graphql/`) accepting HTTP requests with **POST** method and a *json* body containing a graphql query (see [available queries](https://github.com/brunolcarli/Invictus/wiki/Queries) section for specified queries this services makes available).

This section specify the GraphQL object definitions this service returns in response to successful requests received. A same object type may be returned on different queries, or as part of another objects as nested field.

A object is a structured data describing something this service scopes process and serves as information. A object contains a name, a type and attribute fields, with proper name, types and maybe self attribute fields. A queried object with nested attribute fields allows to specify which attribute fields should return in the requests response, since its the main feature the GraphQL serializer offers.

## Available objects

### Player

**Object description**:

Player is a central object on the service. Most the data collected and processed is related to **a player**. So thinking by the service main goal (collect, store, process and generate statistical and tactical information to a Ogame universe) is to organize patterns and time series evolutionary tracking of a real person who is playing the game somewhere in the world. Thinking in a *ingame* scope, most players will be opponents so as Sun Tzu once said:

> "Know the enemy and know yourself in a hundred battles you will never be in peril"

This is quite a plausible justification to group as many data possible one player is generating over time to estimate possible behavior and common patterns the player may present.


<hr />

**Type**:

`PlayerType`

<br /><hr />

**Fields**:

`playerId`: Int

`serverId`: String

`name`: String

`status`: String

`planets`: `List`: [PlanetType]

`scores`: `List`: [ScoreType]

`alliance`: AllianceType

`alliancesFounded`: `List`: [AllianceType]

`scorePrediction`: ScorePrediction

`activityPrediction`: DynamicScalar

`planetsCount`: Int

`rank`: Int

`shipsCount`: Int

`combatReportsCount`: Int

`combatReports`: [CombatReportType]

`weekdayRelativeFrequency`: WeekdayRelativeFrequency

`halfhourRelativeFrequency`: HourRelativeFrequency

`hourRelativeFrequency`: HourRelativeFrequency

`fleetRelativeFrequency`: DynamicScalar

`fleetRecords`: `List`: [FleetRecordType]

<br /><hr />

**JSON simple example**:

A simple example of a `PlayerType` Json response from the API

> NOTE: Not all inner fields are requested on this example!

```json
{
  "data": {
    "player": {
      "playerId": 106323,
      "serverId": "br144",
      "name": "beelzebruno",
      "status": "nan",
      "rank": 233,
      "shipsCount": 27568,
      "combatReportsCount": 6,
      "fleetRelativeFrequency": {
        "Bombardeiro": 0,
        "Cargueiro Grande": 4.76,
        "Cargueiro Pequeno": 0,
        "Caça Ligeiro": 9.52,
        "Caça Pesado": 0,
        "Cruzador": 23.81,
        "Destruidor": 0,
        "Estrela da Morte": 0,
        "Interceptador": 23.81,
        "Nave Colonizadora": 0,
        "Nave de Batalha": 28.57,
        "Pathfinder": 9.52,
        "Reaper": 0,
        "Reciclador": 0,
        "Sonda de Espionagem": 0
      },
      "planets": [
        {
          "galaxy": 3,
          "solarSystem": 382,
          "position": 10,
          "name": "Synnax",
          "rawCoord": "3:382:10"
        },
        {
          "galaxy": 3,
          "solarSystem": 340,
          "position": 8,
          "name": "Terminus",
          "rawCoord": "3:340:8"
        },
        {
          "galaxy": 1,
          "solarSystem": 407,
          "position": 8,
          "name": "Trantor",
          "rawCoord": "1:407:8"
        },
        {
          "galaxy": 2,
          "solarSystem": 310,
          "position": 8,
          "name": "Anacreon",
          "rawCoord": "2:310:8"
        },
        {
          "galaxy": 2,
          "solarSystem": 140,
          "position": 7,
          "name": "Helicon",
          "rawCoord": "2:140:7"
        },
        {
          "galaxy": 4,
          "solarSystem": 230,
          "position": 8,
          "name": "Korell",
          "rawCoord": "4:230:8"
        },
        {
          "galaxy": 1,
          "solarSystem": 152,
          "position": 8,
          "name": "The Vault",
          "rawCoord": "1:152:8"
        }
      ]
    }
  }
}
```

<br /><hr />

### Planet

**Object description**:

A planet is a location point in the universe, it belongs to a player and has unique coordinates X:Y:Z (Galaxy, Solar System, Planet position).

<hr />

**Type**:

`PlanetType`

<br /><hr />

**Fields**:

`galaxy`: Int

`solarSystem`: Int

`position`: Int

`name`: String

`rawCoord`: String


<hr />

**JSON simple example**:

```json
{
  "data": {
    "player": {
      "planets": [
        {
          "galaxy": 3,
          "solarSystem": 382,
          "position": 10,
          "name": "Synnax",
          "rawCoord": "3:382:10"
        },
        {
          "galaxy": 3,
          "solarSystem": 340,
          "position": 8,
          "name": "Terminus",
          "rawCoord": "3:340:8"
        },
        {
          "galaxy": 1,
          "solarSystem": 407,
          "position": 8,
          "name": "Trantor",
          "rawCoord": "1:407:8"
        },
        {
          "galaxy": 2,
          "solarSystem": 310,
          "position": 8,
          "name": "Anacreon",
          "rawCoord": "2:310:8"
        },
        {
          "galaxy": 2,
          "solarSystem": 140,
          "position": 7,
          "name": "Helicon",
          "rawCoord": "2:140:7"
        },
        {
          "galaxy": 4,
          "solarSystem": 230,
          "position": 8,
          "name": "Korell",
          "rawCoord": "4:230:8"
        },
        {
          "galaxy": 1,
          "solarSystem": 152,
          "position": 8,
          "name": "The Vault",
          "rawCoord": "1:152:8"
        }
      ]
    }
  }
}
```

<br /><hr />

### Score

**Object description**:

Score is a set of scores a player has ingame. A score in the scope of this service has a `datetime` field meaning the moment the score data was collected, a set of scores in a datetime range can be used as time series to evaluate a player growth. A `ScoreType` object contain in its body all possible score types a player have *ingame*, the API object internally serializes each score (grouped by its gathering datetime) as a binary object, so the field type representation on the API object is a `DynamicScalar` which has nested dynamic fields that we cannot choose on the request payload, but if exists to a player it always will contain the same structure:

```json
"<SCORE_TYPE>": {
    "score": INT,
    "rank": INT
}
```

Except by the `military` type which brings along the total fleet count:

```json
"military": {
    "score": INT,
    "rank": INT
    "ships": INT
}
```

<hr />

**Type**:

`ScoreType`

<br /><hr />

**Fields**:

`timestamp`: Int

`datetime`: DateTime

`total`: DynamicScalar

`economy`: DynamicScalar

`research`: DynamicScalar

`military`: DynamicScalar

`militaryBuilt`: DynamicScalar

`militaryDestroyed`: DynamicScalar

`militaryLost`: DynamicScalar

`honor`: DynamicScalar


<hr />

**JSON simple example**:

```json
"scores": [
        {
          "timestamp": 1666128578,
          "datetime": "2022-10-18T18:29:38-03:00",
          "total": {
            "score": 1451830,
            "rank": 233
          },
          "economy": {
            "score": 513972,
            "rank": 251
          },
          "research": {
            "score": 381862,
            "rank": 218
          },
          "military": {
            "score": 635041,
            "rank": 213,
            "ships": 27370
          },
          "militaryBuilt": {
            "score": 66110,
            "rank": 287
          },
          "militaryDestroyed": {
            "score": 667659,
            "rank": 256
          },
          "militaryLost": {
            "score": 403431,
            "rank": 207
          },
          "honor": {
            "score": 2515,
            "rank": 231
          }
        },
        {
          "timestamp": 1666132344,
          "datetime": "2022-10-18T19:32:24-03:00",
          "total": {
            "score": 1455928,
            "rank": 233
          },
          "economy": {
            "score": 514415,
            "rank": 251
          },
          "research": {
            "score": 381862,
            "rank": 218
          },
          "military": {
            "score": 638696,
            "rank": 213,
            "ships": 27413
          },
          "militaryBuilt": {
            "score": 66110,
            "rank": 287
          },
          "militaryDestroyed": {
            "score": 671314,
            "rank": 256
          },
          "militaryLost": {
            "score": 403431,
            "rank": 207
          },
          "honor": {
            "score": 2515,
            "rank": 231
          }
        }
      ]
```

<br /><hr />

### Alliance

**Object description**:

An alliance (often called *ally*) is a group that players can share to play united, most like a *guild* or *team*.

<hr />

**Type**:

`AllianceType`

<br /><hr />

**Fields**:

`allyId`: Int

`name`: String

`tag`: String

`founder`: PlayerType

`foundDate`: DateTime

`logo`: String

`homepage`: String

`applicationOpen`: Boolean

`members`: `List`: [PlayerType]

`planetsDistributionCoords`: `List`: [PlanetType]

`planetsDistributionByGalaxy`: DynamicScalar

`playersCount`: Int

`planetsCount`: Int

`shipsCount`: Int

`fleetRelativeFrequency`: DynamicScalar

<hr />

**JSON simple example**:

```json
{
  "data": {
    "alliance": {
      "allyId": 500286,
      "name": "Terror Alliance",
      "tag": "TERROR",
      "logo": "https://s7.gifyu.com/images/35873f7a80e3926afcb678cc8d6ffdff.jpg",
      "homepage": "nan",
      "applicationOpen": null,
      "foundDate": "2022-03-21T14:51:50-03:00",
      "founder": {
        "name": "sotam"
      },
      "planetsDistributionByGalaxy": {
        "1": 15,
        "2": 16,
        "3": 28,
        "4": 7,
        "5": 9,
        "6": 0,
        "7": 0,
        "8": 0,
        "9": 0
      },
      "playersCount": 10,
      "planetsCount": 75,
      "shipsCount": 4242043,
      "fleetRelativeFrequency": {
        "Bombardeiro": 8.33,
        "Cargueiro Grande": 8.33,
        "Cargueiro Pequeno": 8.33,
        "Caça Ligeiro": 8.33,
        "Caça Pesado": 8.33,
        "Cruzador": 8.33,
        "Destruidor": 8.33,
        "Estrela da Morte": 8.33,
        "Interceptador": 0,
        "Nave Colonizadora": 8.33,
        "Nave de Batalha": 0,
        "Pathfinder": 0,
        "Reaper": 8.33,
        "Reciclador": 8.33,
        "Sonda de Espionagem": 8.33
      },
      "members": [
        {
          "name": "sr spock"
        },
        {
          "name": "sotam"
        },
        {
          "name": "ZZ TOP"
        },
        ...
        {
          "name": "RED"
        }
      ],
      "planetsDistributionCoords": [
        {
          "rawCoord": "1:170:14"
        },
        {
          "rawCoord": "1:194:4"
        },
        {
          "rawCoord": "1:216:7"
        },
        {
          "rawCoord": "1:218:8"
        },
        ...
        },
        {
          "rawCoord": "2:290:14"
        },
        {
          "rawCoord": "2:314:8"
        }
      ]
    }
  }
}
```

<br /><hr />

### Score Prediction

**Object description**:

The score prediction is a player inner attribute field which ~tries to~ forecast the player mean score (the total type) for the next 14 days ahead based on the past scores (the total type) collected. This object also brings the past prediction for future comparisons and the samples used to train the machine learning regression model.

<hr />

**Type**:

`ScorePrediction`

<br /><hr />

**Fields**:

`sampleScores`: `List`: [Float]

`sampleDates`: `List`: [String]

`futureDates`: `List`: [String]

`scorePredictions`: `List`: [Float]

`lastPredictions`: LastScorePredictionType

<hr />

**JSON simple example**:

```json
{
  "data": {
    "player": {
      "scorePrediction": {
        "sampleScores": [
          438477,
          449829.07692307694,
          467364.5,
          548972,
          579529.6,
          610614.3,
          634221.3076923077,
          678788.8181818182,
          719981.1666666666,
          745256.5384615385,
          800654.5714285715,
          806511.0909090909,
          855780.2307692308,
          871831.9,
          907595.5384615385,
          913670.5,
          992548.6923076923,
          1008330.8181818182,
          1039933.0769230769,
          1066870.6,
          1116450.2727272727,
          1209909.3636363635,
          1220428.6666666667,
          1278578.9,
          1293879.4,
          1330734.7,
          1348249.3636363635,
          1365712.5555555555,
          1374335.4,
          1418661.9090909092,
          1448435,
          1462318.2
        ],
        "sampleDates": [
          "2022-10-04",
          "2022-10-05",
          "2022-10-05",
          "2022-10-06",
          "2022-10-06",
          "2022-10-07",
          "2022-10-07",
          "2022-10-07",
          "2022-10-08",
          "2022-10-08",
          "2022-10-09",
          "2022-10-09",
          "2022-10-10",
          "2022-10-10",
          "2022-10-11",
          "2022-10-11",
          "2022-10-12",
          "2022-10-12",
          "2022-10-12",
          "2022-10-13",
          "2022-10-13",
          "2022-10-14",
          "2022-10-14",
          "2022-10-15",
          "2022-10-15",
          "2022-10-16",
          "2022-10-16",
          "2022-10-17",
          "2022-10-17",
          "2022-10-18",
          "2022-10-18",
          "2022-10-18"
        ],
        "futureDates": [
          "2022-10-18",
          "2022-10-19",
          "2022-10-19",
          "2022-10-20",
          "2022-10-20",
          "2022-10-21",
          "2022-10-21",
          "2022-10-22",
          "2022-10-22",
          "2022-10-23",
          "2022-10-23",
          "2022-10-23",
          "2022-10-24",
          "2022-10-24"
        ],
        "scorePredictions": [
          1462318.2,
          1681556.809619195,
          1692908.886542272,
          1710444.309619195,
          1792051.809619195,
          1822609.4096191952,
          1853694.109619195,
          1877301.1173115028,
          1921868.6278010132,
          1963060.9762858616,
          1988336.3480807336,
          2043734.3810477667,
          2049590.9005282861,
          2098860.040388426
        ],
        "lastPredictions": {
          "dates": [
            "2022-10-18",
            "2022-10-19",
            "2022-10-19",
            "2022-10-20",
            "2022-10-20",
            "2022-10-21",
            "2022-10-21",
            "2022-10-22",
            "2022-10-22",
            "2022-10-23",
            "2022-10-23",
            "2022-10-23",
            "2022-10-24",
            "2022-10-24"
          ],
          "predictions": [
            1462318.2,
            1681556.809619195,
            1692908.886542272,
            1710444.309619195,
            1792051.809619195,
            1822609.4096191952,
            1853694.109619195,
            1877301.1173115028,
            1921868.6278010132,
            1963060.9762858616,
            1988336.3480807336,
            2043734.3810477667,
            2049590.9005282861,
            2098860.040388426
          ]
        }
      }
    }
  }
}
```

<br /><hr />

### Combat Report

**Object description**:

Describes a combat report posted on game forum (for the specific universe) to group combat ships used by each player. The fleet used on combat is presented as `DynamicScalar` and will bring the involved player nicknames as *key* to the used ships.

<hr />

**Type**:

`CombatReportType`

<br /><hr />

**Fields**:

`title`: String

`url`: String

`winner`: String

`date`: Date

`attackersFleet`: DynamicScalar

`defendersFleet`: DynamicScalar

`attackerPlayers`: `List`: [PlayerType]

`defenderPlayers`: `List`: [PlayerType]

<hr />

**JSON simple example**:

```json
{
  "data": {
    "combatReport": {
      "title": "[PT: 138.235.000] Adonay [13Tribos] & beelzebruno [13Tribos] vs. Marshal Vostok [LEDU] (A: 29.690.000, D: 108.545.000)",
      "url": "https://forum.pt.ogame.gameforge.com/forum/thread/14763-pt-138-235-000-adonay-13tribos-beelzebruno-13tribos-vs-marshal-vostok-ledu-a-29/",
      "winner": "attackers",
      "date": "2022-08-10",
      "attackersFleet": {
        "Adonay [13Tribos]": {
          "ships": {
            "Caça Ligeiro": 1628,
            "Caça Pesado": 2,
            "Cruzador": 81,
            "Interceptador": 11,
            "Pathfinder": 69,
            "Cargueiro Pequeno": 7,
            "Cargueiro Grande": 680
          }
        },
        "beelzebruno [13Tribos]": {
          "ships": {
            "Caça Ligeiro": 1500,
            "Cruzador": 800,
            "Nave de Batalha": 485,
            "Interceptador": 900,
            "Pathfinder": 1000
          }
        }
      },
      "defendersFleet": {
        "Marshal Vostok [LEDU]": {
          "ships": {
            "Cargueiro Pequeno": 747,
            "Cargueiro Grande": 225,
            "Caça Ligeiro": 196,
            "Caça Pesado": 1802,
            "Cruzador": 1132,
            "Nave de Batalha": 164,
            "Reciclador": 40,
            "Sonda de Espionagem": 15227,
            "Bombardeiro": 93,
            "Destruidor": 45,
            "Interceptador": 67,
            "Pathfinder": 44
          },
          "defenses": {
            "Lançador de Mísseis": 632,
            "Laser Ligeiro": 1500,
            "Pequeno Escudo Planetário": 1,
            "Grande Escudo Planetário": 1
          }
        }
      }
    }
  }
}
```

<br /><hr />

### Last Score Prediction

**Object description**:

A record of the last score prediction of a player. This is a nested attribute field of `ScorePrediction` of a `PlayerType`.


<hr />

**Type**:

`LastScorePredictionType`

<br /><hr />

**Fields**:

`dates`: `List`: [String]

`predictions`: `List`: [Float]

<hr />

**JSON simple example**:

```json
{
  "data": {
    "player": {
      "scorePrediction": {
        "lastPredictions": {
          "dates": [
            "2022-10-18",
            "2022-10-19",
            "2022-10-19",
            "2022-10-20",
            "2022-10-20",
            "2022-10-21",
            "2022-10-21",
            "2022-10-22",
            "2022-10-22",
            "2022-10-23",
            "2022-10-23",
            "2022-10-23",
            "2022-10-24",
            "2022-10-24"
          ],
          "predictions": [
            1462318.2,
            1681556.809619195,
            1692908.886542272,
            1710444.309619195,
            1792051.809619195,
            1822609.4096191952,
            1853694.109619195,
            1877301.1173115028,
            1921868.6278010132,
            1963060.9762858616,
            1988336.3480807336,
            2043734.3810477667,
            2049590.9005282861,
            2098860.040388426
          ]
        }
      }
    }
  }
}
```

<br /><hr />

### Weekday Relative Frequency

**Object description**:

This is an `PlayerType` nested attribute field which estimates the player weekdays with more *ingame* activity based on previous score growth difference between each weekday. In other words, it shows each day of the week percentage chance the player has to be online playing, considering the higher and lower standard deviations.

<hr />

**Type**:

`WeekdayRelativeFrequency`

<br /><hr />

**Fields**:

`weekdays`: `List`: [String]

`relativeFrequency`: `List`: [Float]

`highStd`: `List`: [Float]

`lowStd`: `List`: [Float]

<hr />

**JSON simple example**:

```json
{
  "data": {
    "player": {
      "weekdayRelativeFrequency": {
        "weekdays": [
          "Monday",
          "Tuesday",
          "Wednesday",
          "Thursday",
          "Friday",
          "Saturday",
          "Sunday"
        ],
        "relativeFrequency": [
          14.64,
          15.95,
          14.85,
          13.96,
          16.64,
          13.12,
          10.83
        ],
        "highStd": [
          26.07,
          28.5,
          26.46,
          24.8,
          29.8,
          23.26,
          19.07
        ],
        "lowStd": [
          5.36,
          5.94,
          5.45,
          5.06,
          6.26,
          4.7,
          3.76
        ]
      }
    }
  }
}
```

<br /><hr />

### Hour Relative Frequency

**Object description**:

This is an `PlayerType` nested attribute field which estimates the player hour of the day with more *ingame* activity based on previous score growth difference between each data point collected in a specific hour of the day. In other words, it shows each hour of a day percentage chance the player has to be online playing, considering the higher and lower standard deviations.

<hr />

**Type**:

`HourRelativeFrequency`

<br /><hr />

**Fields**:

`hours`: `List`: [String]

`relativeFrequency`: `List`: [Float]

`highStd`: `List`: [Float]

`lowStd`: `List`: [Float]

<hr />

**JSON simple example**:


```json
{
  "data": {
    "player": {
      "hourRelativeFrequency": {
        "hours": [
          "00:00",
          "01:00",
          "02:00",
          "03:00",
          "04:00",
          "05:00",
          "06:00",
          "07:00",
          "08:00",
          "09:00",
          "10:00",
          "11:00",
          "12:00",
          "13:00",
          "14:00",
          "15:00",
          "16:00",
          "17:00",
          "18:00",
          "19:00",
          "20:00",
          "21:00",
          "22:00",
          "23:00"
        ],
        "relativeFrequency": [
          13.22,
          3.72,
          10.1,
          0.95,
          5.55,
          0.47,
          0.83,
          3.82,
          2.13,
          1.27,
          1.05,
          1.2,
          2.1,
          0.36,
          1.12,
          1.03,
          1.44,
          3.03,
          2.64,
          3.86,
          8.33,
          11.81,
          8.15,
          11.82
        ],
        "highStd": [
          23.45,
          6.42,
          17.75,
          1.62,
          9.64,
          0.8,
          1.42,
          6.59,
          3.67,
          2.17,
          1.79,
          2.05,
          3.6,
          0.62,
          1.91,
          1.76,
          2.47,
          5.22,
          4.54,
          6.67,
          14.57,
          20.86,
          14.25,
          20.88
        ],
        "lowStd": [
          4.75,
          1.16,
          3.47,
          0.28,
          1.78,
          0.14,
          0.25,
          1.19,
          0.65,
          0.38,
          0.31,
          0.36,
          0.64,
          0.11,
          0.33,
          0.31,
          0.43,
          0.93,
          0.81,
          1.21,
          2.79,
          4.16,
          2.72,
          4.16
        ]
      }
    }
  }
}
```

<br /><hr />

### Fleet Record

**Object description**:

Not all players posts its combat reports on forum, so to colaborate with player (and universe) fleet frequency analysis is is able to manually register a player fleet in a specific moment and coordinate, this object defines the planet coords and the fleet listed. Since this is a manually recorded data (through API mutation) it brigs the `UserType` that recorded the data on the database (for auditorship purposes if needed). The `fleet` field is a `DynamicScalar` that brings the ship names as *key* to the number (count) of that specific ship on the record date and time.

<hr />

**Type**:

`FleetRecordType`

<br /><hr />

**Fields**:

`datetime`: DateTime

`player`: PlayerType

`recordedBy`: UserType

`fleet`: DynamicScalar

`coord`: String

<hr />

**JSON simple example**:

```json
{
  "data": {
    "fleetRecords": [
      {
        "datetime": "2022-10-15T02:08:01-03:00",
        "fleet": {
          "Heavy Fighter": 275
        },
        "coord": "3:390:10",
        "recordedBy": {
          "username": "beelzebruno"
        },
        "player": {
          "name": "Commodore Pallas"
        }
      },
      {
        "datetime": "2022-10-15T02:09:10-03:00",
        "fleet": {
          "Light Fighter": 3805,
          "Cruiser": 178,
          "Battleship": 24,
          "Battlecruiser": 4,
          "Large Cargo": 1045,
          "Colony Ship": 5,
          "Espionage Probe": 17
        },
        "coord": "3:390:10",
        "recordedBy": {
          "username": "beelzebruno"
        },
        "player": {
          "name": "Commodore Pallas"
        }
      },
      ...
      {
        "datetime": "2022-10-16T01:20:41-03:00",
        "fleet": {
          "Light Fighter": 1000,
          "Heavy Fighter": 650,
          "Cruiser": 60,
          "Battleship": 400,
          "Battlecruiser": 300,
          "Bomber": 300,
          "Destroyer": 300,
          "Reaper": 4,
          "Pathfinder": 1,
          "Small Cargo": 8746,
          "Large Cargo": 52,
          "Colony Ship": 2,
          "Recycler": 281,
          "Espionage Probe": 4058
        },
        "coord": "3:380:4",
        "recordedBy": {
          "username": "beelzebruno"
        },
        "player": {
          "name": "Faake"
        }
      }
    ]
  }
}
```

<br /><hr />

### User

**Object description**:

A custom user object that has credentials to use access required features on the service (such as record a player `FleetRecordType`.

<hr />

**Type**:

`UserType`

<br /><hr />

**Fields**:

`username`: String

<hr />

**JSON simple example**:

> NOTE: The `recordedBy` field is the user `UserType` object:

```json
{
    "datetime": "2022-10-15T02:08:01-03:00",
    "recordedBy": {
        "username": "beelzebruno"
    }
}
```

<br /><hr />


