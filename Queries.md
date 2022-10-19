# Queries

This section illustrates the GraphQL queries (read operations) accepted by the service.

## player

*Type*: `PlayerType`

<br />

**Arguments**:

`name_Icontains`: String
Filter by player full or partial name.

`status`: String
Filter by player status.

`playerId`: Int
Filter by player ingame ID.

`datetime_Lte`: DateTime
Filter player score collected on lesser or equal inputed datetime.

`datetime_Gte`: DateTime
Filter player score collected on greater or equal inputed datetime.

<br />

**Request example**:

```json
query {
  player(name_Icontains: "beelzebruno"){
    name
    rank
    shipsCount
    combatReportsCount
  }
}
```

<br />

**Response example**:

```json
{
  "data": {
    "player": {
      "name": "beelzebruno",
      "rank": 233,
      "shipsCount": 29797,
      "combatReportsCount": 6
    }
  }
}
```

<br /><hr />


## players

**Type**: `List`: `PlayerType`


<br />

**Arguments**:

`name_In`: [String]
Filter by players full name.

`status`: String
Filter by player status.

`status_In`: [String]
Filter players by possible status

`rank_Gte`: Int
Filter player by rank greather equal value

`rank_Lte`: Int
Filter player by rank lesser equal value

`datetime_Gte`: DateTime
Filter player score collected on greater or equal inputed datetime.

<br />

**Request example**:

```json
query {
  players(rank_Gte: 10 rank_Lte: 15){
    name
    rank
    shipsCount
    combatReportsCount
  }
}
```



<br />

**Response example**:

```json
{
  "data": {
    "players": [
      {
        "name": "Ban Ban",
        "rank": 10,
        "shipsCount": 312692,
        "combatReportsCount": 1
      },
      {
        "name": "Queijo",
        "rank": 11,
        "shipsCount": 34401263,
        "combatReportsCount": 14
      },
      {
        "name": "minoutauro",
        "rank": 12,
        "shipsCount": 24287813,
        "combatReportsCount": 4
      },
      {
        "name": "Fanatico",
        "rank": 13,
        "shipsCount": 630228,
        "combatReportsCount": 0
      },
      {
        "name": "Dragon Hell",
        "rank": 14,
        "shipsCount": 185502,
        "combatReportsCount": 0
      },
      {
        "name": "Perdidim",
        "rank": 15,
        "shipsCount": 193843,
        "combatReportsCount": 6
      }
    ]
  }
}
```

<br /><hr />


## alliances

**Type**: `List`: `AllianceType`


<br />

**Arguments**:

`name_Icontains`: String

`allyId`: Int

<br />

**Request example**:

```json
query {
  alliances(name_Icontains: "ali"){
    name
    playersCount
    planetsCount
    shipsCount
  }
}
```

<br />

**Response example**:

```json
{
  "data": {
    "alliances": [
      {
        "name": "Ali-Templaria",
        "playersCount": 1,
        "planetsCount": 7,
        "shipsCount": 10
      },
      {
        "name": "Alianca Galatica de Sirius",
        "playersCount": 1,
        "planetsCount": 9,
        "shipsCount": 155840
      }
    ]
  }
}
```

<br /><hr />


## alliance

**Type**: `AllianceType`


<br />

**Arguments**:


`name_Icontains`: String

`allyId`: Int



<br />

**Request example**:

```json
query {
  alliance(name_Icontains: "13_Tr"){
    name
    playersCount
    planetsCount
    shipsCount
  }
}
```

<br />

**Response example**:
```json
{
  "data": {
    "alliance": {
      "name": "13_Tribos",
      "playersCount": 10,
      "planetsCount": 75,
      "shipsCount": 591896
    }
  }
}
```

<br /><hr />


## scores

**Type**: `ScoreType`

<br />

**Arguments**:


<br />

**Request example**:

```json
query {
  scores{
    datetime
    total
  }
}
```

> NOTE: It is not recommended to query all scores like this at once, since many data have to be serialized by the API, it may never return due to timeout. Its recommended to query scores inside a `PlayerType` object passing a `datetime_Gte`/`datetime_Lte` argument

<br /><hr />


## combatReports

**Type**: `List`: `CombatReportType`


<br />

**Arguments**:

`attackerPlayers_Name_In`: [String]
Filter reports by attackers player name

`defenderPlayers_Name_In`: [String]
Filter reports by defenders player name

`title_Icontains`: String
Filter reports by partial title content

`date_Gte`: Date
Filter reports from dates greater or equal inputed date

`date_Lte`: Date
Filter reports from dates lesser or equal inputed date

`winner`: String
Filter reports by win result: [attackers, defenders, draw]


<br />

**Request example**:

```json
query {
  combatReports(title_Icontains: "vader") {
    title
    url
    winner
    date
    attackersFleet
    defendersFleet
  }
}
```

<br />

**Response example**:

```json
{
  "data": {
    "combatReports": [
      {
        "title": "[PT: 2.162.651.000] Lord_vader bw [MdR] vs. Perdidim [SIENA] (A: 5.317.000, D: 2.157.334.000)LT3.319.765.735:",
        "url": "https://forum.pt.ogame.gameforge.com/forum/thread/14645-pt-2-162-651-000-lord-vader-bw-mdr-vs-perdidim-siena-a-5-317-000-d-2-157-334-000/",
        "winner": "attackers",
        "date": "2022-09-19",
        "attackersFleet": {
          "Lord_vader bw [MdR]": {
            "ships": {
              "Interceptador": 1202334,
              "Pathfinder": 19165
            }
          }
        },
        "defendersFleet": {
          "Perdidim [SIENA]": {
            "ships": {
              "Cargueiro Pequeno": 1822,
              "Cargueiro Grande": 155706,
              "Caça Ligeiro": 37,
              "Cruzador": 514,
              "Nave Colonizadora": 1,
              "Reciclador": 894,
              "Sonda de Espionagem": 198,
              "Bombardeiro": 864,
              "Estrela da Morte": 1,
              "Pathfinder": 162
            },
            "defenses": {
              "Lançador de Mísseis": 77460,
              "Laser Ligeiro": 36,
              "Laser Pesado": 6,
              "Canhão de Gauss": 64
            }
          }
        }
      },
      {
        "title": "[PT: 529.229.000] Lord_vader bw [MdR] vs. Elfo inquieto [B R E H] (A: 9.885.000, D: 519.344.000)LT:925.765.611",
        "url": "https://forum.pt.ogame.gameforge.com/forum/thread/14646-pt-529-229-000-lord-vader-bw-mdr-vs-elfo-inquieto-b-r-e-h-a-9-885-000-d-519-344/",
        "winner": "attackers",
        "date": "2022-09-19",
        "attackersFleet": {
          "Lord_vader bw [MdR]": {
            "ships": {
              "Interceptador": 100000,
              "Pathfinder": 15000
            }
          }
        },
        "defendersFleet": {
          "Elfo inquieto [B R E H]": {
            "ships": {
              "Cargueiro Grande": 33862,
              "Estrela da Morte": 2,
              "Pathfinder": 3000
            },
            "defenses": {}
          }
        }
      },
      {
        "title": "[PT: 935.532.000] Lord_vader bw [MdR] vs. mack3 [SIENA] (A: 2.326.000, D: 933.206.000)LT:1.416.601.362",
        "url": "https://forum.pt.ogame.gameforge.com/forum/thread/14644-pt-935-532-000-lord-vader-bw-mdr-vs-mack3-siena-a-2-326-000-d-933-206-000-lt-1-4/",
        "winner": "attackers",
        "date": "2022-09-19",
        "attackersFleet": {
          "Lord_vader bw [MdR]": {
            "ships": {
              "Interceptador": 150000,
              "Pathfinder": 29158
            }
          }
        },
        "defendersFleet": {
          "mack3 [SIENA]": {
            "ships": {
              "Cargueiro Grande": 76518,
              "Nave Colonizadora": 1,
              "Reciclador": 275,
              "Estrela da Morte": 1
            },
            "defenses": {}
          }
        }
      },
      {
        "title": "[PT: 1.144.292.000] Lord_vader bw [MdR] vs. Perdidim [SIENA] (A: 920.000, D: 1.143.372.000)LT:4.575.207.367",
        "url": "https://forum.pt.ogame.gameforge.com/forum/thread/14176-pt-1-144-292-000-lord-vader-bw-mdr-vs-perdidim-siena-a-920-000-d-1-143-372-000-l/",
        "winner": "attackers",
        "date": "2022-10-07",
        "attackersFleet": {
          "Lord_vader bw [MdR]": {
            "ships": {
              "Interceptador": 1000000,
              "Pathfinder": 28200
            }
          }
        },
        "defendersFleet": {
          "Perdidim [SIENA]": {
            "ships": {
              "Cargueiro Pequeno": 1000,
              "Cargueiro Grande": 89695,
              "Nave Colonizadora": 1,
              "Reciclador": 2500,
              "Estrela da Morte": 1
            },
            "defenses": {
              "Lançador de Mísseis": 224,
              "Laser Ligeiro": 122,
              "Laser Pesado": 28,
              "Canhão de Gauss": 188,
              "Pequeno Escudo Planetário": 1,
              "Grande Escudo Planetário": 1
            }
          }
        }
      },
      {
        "title": "[PT: 4.835.766.000] Lord_vader bw [MdR] vs. Lord Corona [Kveira] (A: 36.465.000, D: 4.799.301.000:)LT:3.203.190.825:",
        "url": "https://forum.pt.ogame.gameforge.com/forum/thread/14047-pt-4-835-766-000-lord-vader-bw-mdr-vs-lord-corona-kveira-a-36-465-000-d-4-799-30/",
        "winner": "draw",
        "date": "2022-06-24",
        "attackersFleet": {
          "Lord_vader bw [MdR]": {
            "ships": {
              "Interceptador": 200000
            }
          }
        },
        "defendersFleet": {
          "Lord Corona [Kveira]": {
            "ships": {
              "Cargueiro Pequeno": 68259,
              "Cargueiro Grande": 47685,
              "Caça Ligeiro": 511630,
              "Caça Pesado": 57398,
              "Cruzador": 9328,
              "Nave de Batalha": 3043,
              "Nave Colonizadora": 1,
              "Reciclador": 762,
              "Sonda de Espionagem": 163458,
              "Estrela da Morte": 5,
              "Interceptador": 42,
              "Reaper": 6,
              "Pathfinder": 22539
            },
            "defenses": {}
          }
        }
      },
      {
        "title": "[PT: 1.595.092.000] Lord_vader bw [MdR] vs. Perdidim [SIENA] (A: 3.014.000, D: 1.592.078.000)LT:6.580.468.763",
        "url": "https://forum.pt.ogame.gameforge.com/forum/thread/14046-pt-1-595-092-000-lord-vader-bw-mdr-vs-perdidim-siena-a-3-014-000-d-1-592-078-000/",
        "winner": "attackers",
        "date": "2022-06-24",
        "attackersFleet": {
          "Lord_vader bw [MdR]": {
            "ships": {
              "Interceptador": 300000,
              "Pathfinder": 28262
            }
          }
        },
        "defendersFleet": {
          "Perdidim [SIENA]": {
            "ships": {
              "Cargueiro Grande": 131638,
              "Nave Colonizadora": 1,
              "Estrela da Morte": 1
            },
            "defenses": {
              "Lançador de Mísseis": 21,
              "Canhão de Gauss": 10,
              "Canhão de Plasma": 15,
              "Pequeno Escudo Planetário": 1
            }
          }
        }
      },
      {
        "title": "[TOT: 22.925.000] nikiforenko vs. LORD VADER 2020 (A: 841.000, D: 22.084.000)",
        "url": "https://forum.pt.ogame.gameforge.com/forum/thread/7003-tot-22-925-000-nikiforenko-vs-lord-vader-2020-a-841-000-d-22-084-000/",
        "winner": null,
        "date": null,
        "attackersFleet": {},
        "defendersFleet": {}
      },
      {
        "title": "[PT: 37.925.000] nikiforenko vs. LORD VADER 2020 (A: 7.435.000, D: 30.490.000)",
        "url": "https://forum.pt.ogame.gameforge.com/forum/thread/6965-pt-37-925-000-nikiforenko-vs-lord-vader-2020-a-7-435-000-d-30-490-000/",
        "winner": "attackers",
        "date": "2020-09-25",
        "attackersFleet": {
          "nikiforenko": {
            "ships": {
              "Cruzador": 923,
              "Nave de Batalha": 781,
              "Interceptador": 76,
              "Reaper": 298,
              "Cargueiro Pequeno": 2000
            }
          }
        },
        "defendersFleet": {
          "LORD VADER 2020": {
            "ships": {
              "Sonda de Espionagem": 17,
              "Satélite Solar": 1000
            },
            "defenses": {
              "Lançador de Mísseis": 10513,
              "Laser Ligeiro": 343,
              "Laser Pesado": 209,
              "Canhão de Gauss": 105,
              "Canhão de Íons": 73,
              "Pequeno Escudo Planetário": 1,
              "Grande Escudo Planetário": 1
            }
          }
        }
      }
    ]
  }
}
```

<br /><hr />


## combatReport

**Type**: `CombatReportType`


<br />

**Arguments**:

`attackerPlayers_Name_In`: [String]
Filter reports by attackers player name

`defenderPlayers_Name_In`: [String]
Filter reports by defenders player name

`title_Icontains`: String!
Filter reports by partial title content

`date_Gte`: Date
Filter reports from dates greater or equal inputed date

`date_Lte`: Date
Filter reports from dates lesser or equal inputed date

`winner`: String
Filter reports by win result: [attackers, defenders, draw]



<br />

**Request example**:

```json
query {
  combatReport(title_Icontains: "Adonay [13Tribos] & beelzebruno") {
    title
    url
    winner
    date
    attackersFleet
    defendersFleet
  }
}
```

<br />

**Response example**:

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


## universeFleetRelativeFrequency

**Type**: `DynamicScalar`


<br />

**Arguments**:


<br />

**Request example**:

```json
query {
  universeFleetRelativeFrequency
}
```


<br />

**Response example**:

```json
{
  "data": {
    "universeFleetRelativeFrequency": {
      "Bombardeiro": 5.59,
      "Cargueiro Grande": 6.84,
      "Cargueiro Pequeno": 6.36,
      "Caça Ligeiro": 8.08,
      "Caça Pesado": 7.47,
      "Cruzador": 9.65,
      "Destruidor": 5.82,
      "Estrela da Morte": 2.83,
      "Interceptador": 10.8,
      "Nave Colonizadora": 2.46,
      "Nave de Batalha": 9.84,
      "Pathfinder": 6.48,
      "Reaper": 5.98,
      "Reciclador": 5.21,
      "Sonda de Espionagem": 6.56
    }
  }
}
```

<br /><hr />

## fleetRecords

**Type**: `List`: `FleetRecordType`

<br />

**Arguments**:


<br />

**Request example**:

```json
query {
  fleetRecords {
    datetime
    fleet
    coord
    player{
      name
    }
    recordedBy{
      username
    }
  }
}
```

<br />

**Response example**:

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
        "player": {
          "name": "Commodore Pallas"
        },
        "recordedBy": {
          "username": "beelzebruno"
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
        "player": {
          "name": "Commodore Pallas"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
      {
        "datetime": "2022-10-15T02:23:18-03:00",
        "fleet": {
          "Light Fighter": 814,
          "Heavy Fighter": 94,
          "Cruiser": 37,
          "Bomber": 12,
          "Pathfinder": 20,
          "Small Cargo": 220,
          "Large Cargo": 260,
          "Recycler": 40,
          "Espionage Probe": 68
        },
        "coord": "3:381:6",
        "player": {
          "name": "Marshal Vostok"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
      {
        "datetime": "2022-10-15T02:38:13-03:00",
        "fleet": {
          "Light Fighter": 740,
          "Small Cargo": 45,
          "Large Cargo": 490,
          "Recycler": 52
        },
        "coord": "3:366:4",
        "player": {
          "name": "President Apollo"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
      {
        "datetime": "2022-10-15T12:47:48-03:00",
        "fleet": {
          "Light Fighter": 360,
          "Heavy Fighter": 355,
          "Cruiser": 192,
          "Battleship": 33,
          "Battlecruiser": 17
        },
        "coord": "2:219:6",
        "player": {
          "name": "Admiral Galaxy"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
      {
        "datetime": "2022-10-15T13:14:46-03:00",
        "fleet": {
          "Light Fighter": 433,
          "Heavy Fighter": 69,
          "Cruiser": 292,
          "Battleship": 27,
          "Battlecruiser": 23
        },
        "coord": "2:219:7",
        "player": {
          "name": "Admiral Galaxy"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
      {
        "datetime": "2022-10-15T13:20:41-03:00",
        "fleet": {
          "Light Fighter": 367,
          "Heavy Fighter": 355,
          "Cruiser": 272,
          "Battleship": 30,
          "Battlecruiser": 23
        },
        "coord": "2:219:8",
        "player": {
          "name": "Admiral Galaxy"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
      {
        "datetime": "2022-10-15T13:23:38-03:00",
        "fleet": {
          "Light Fighter": 354,
          "Heavy Fighter": 368,
          "Cruiser": 266,
          "Battleship": 57,
          "Battlecruiser": 25
        },
        "coord": "2:219:9",
        "player": {
          "name": "Admiral Galaxy"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
      {
        "datetime": "2022-10-15T14:50:19-03:00",
        "fleet": {
          "Light Fighter": 361,
          "Heavy Fighter": 419,
          "Cruiser": 144,
          "Battleship": 23,
          "Battlecruiser": 11
        },
        "coord": "2:219:11",
        "player": {
          "name": "Admiral Galaxy"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
      {
        "datetime": "2022-10-15T14:53:24-03:00",
        "fleet": {
          "Light Fighter": 357,
          "Heavy Fighter": 322,
          "Cruiser": 210,
          "Battleship": 12,
          "Battlecruiser": 15
        },
        "coord": "2:219:12",
        "player": {
          "name": "Admiral Galaxy"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
      {
        "datetime": "2022-10-15T20:40:21-03:00",
        "fleet": {
          "Heavy Fighter": 180,
          "Cruiser": 100,
          "Small Cargo": 288,
          "Espionage Probe": 50
        },
        "coord": "3:380:4",
        "player": {
          "name": "Faake"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
      {
        "datetime": "2022-10-15T23:03:04-03:00",
        "fleet": {
          "Light Fighter": 10856445,
          "Heavy Fighter": 7144021,
          "Cruiser": 8058684,
          "Battleship": 9076493,
          "Battlecruiser": 972480,
          "Bomber": 117067,
          "Destroyer": 836745,
          "Deathstar": 3165,
          "Reaper": 71276,
          "Small Cargo": 203161,
          "Large Cargo": 167000,
          "Colony Ship": 398,
          "Recycler": 2007665,
          "Espionage Probe": 7876
        },
        "coord": "3:268:4",
        "player": {
          "name": "Lord_vader bw"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      },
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
        "player": {
          "name": "Faake"
        },
        "recordedBy": {
          "username": "beelzebruno"
        }
      }
    ]
  }
}
```

<br /><hr />
