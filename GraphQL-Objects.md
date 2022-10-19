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


<hr />

**Type**:


<br /><hr />

**Fields**:

<hr />

**JSON simple example**:

<br /><hr />

### Score Prediction

**Object description**:


<hr />

**Type**:


<br /><hr />

**Fields**:

<hr />

**JSON simple example**:

<br /><hr />

### Combat Report

**Object description**:


<hr />

**Type**:


<br /><hr />

**Fields**:

<hr />

**JSON simple example**:

<br /><hr />

### Last Score Prediction

**Object description**:


<hr />

**Type**:


<br /><hr />

**Fields**:

<hr />

**JSON simple example**:

<br /><hr />

### Weekday Relative Frequency

**Object description**:


<hr />

**Type**:


<br /><hr />

**Fields**:

<hr />

**JSON simple example**:

<br /><hr />

### Hour Relative Frequency

**Object description**:


<hr />

**Type**:


<br /><hr />

**Fields**:

<hr />

**JSON simple example**:

<br /><hr />

### Fleet Record

**Object description**:


<hr />

**Type**:


<br /><hr />

**Fields**:

<hr />

**JSON simple example**:

<br /><hr />

### User

**Object description**:


<hr />

**Type**:


<br /><hr />

**Fields**:

<hr />

**JSON simple example**:

<br /><hr />
