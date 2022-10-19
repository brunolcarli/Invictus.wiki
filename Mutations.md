Mutations are, in resume, write operation requests sent to the service. In other words is a query that contains input data to create or update an object in the database.

For security purposes the current available mutations are restricted or protected through service authentication.

The available mutations are listed bellow:

## logIn

Requests n session token through user validation. The user must exists on the database.

**Arguments**:

`username`: String!

`password`: String!

<br />

**Request example**:

```js
mutation{
  logIn(username: "foo" password: "baz"){
    token
  }
}
```

**Response example**:

> NOTE: The tokens used as example are merely illustrative and don't matches with the JWT pattern. These examples are just for mechanics explanation.

```json
{
  "data": {
    "logIn": {
      "token": "7676asyg67asfs7afASCYT.asbdyasuydsavuyv9879hgGUYG77.kjahsiudshaiuIUYGU_jhsdhgsvjhs-12hsh"
    }
  }
}
```

<br /><hr />

## validateUserToken

Validates a user token returning the username and the token expiration timestamp.


**Arguments**:

`token`: String!

**Request example**:

```js
mutation{
  validateUserToken(token: "7676asyg67asfs7afASCYT.asbdyasuydsavuyv9879hgGUYG77.kjahsiudshaiuIUYGU_jhsdhgsvjhs-12hsh"){
    payload
  }
}
```


**Response example**:


```json
{
  "data": {
    "validateUserToken": {
      "payload": {
        "username": "beelzebruno",
        "exp": 1666194985,
        "origIat": 1666194685
      }
    }
  }
}
```

<br /><hr />

## refreshUserToken

Refresh the token session expiring date.

**Arguments**:

`token`: String!

**Request example**:

```js
mutation{
  refreshUserToken(token: "7676asyg67asfs7afASCYT.asbdyasuydsavuyv9879hgGUYG77.kjahsiudshaiuIUYGU_jhsdhgsvjhs-12hsh"){
    token
    payload
  }
}
```

**Response example**:

```json
{
  "data": {
    "refreshUserToken": {
      "token": "asbhasbiuYUG7.687s6ug&Tjhgdhsbuydfsjhfvsuy.kjahsiudshaiuIUYGU_jhsdhgsvjhs-12hsh",
      "payload": {
        "username": "beelzebruno",
        "exp": 1666195538,
        "origIat": 1666194685
      }
    }
  }
}
```

<br /><hr />

## createFleetRecord

Creates a fleet report registry of a number of specific ships of a `PlayerType` in a planet coordinate. This mutation is protected an requires the Authentication header to be sent with the Bearer token.

**Inputs**:

`playerId`: Int!

`coord`: String

`fleet`: DynamicScalar!

`username`: String!

**Request example**:

```js
mutation{
    createFleetRecord(input: {
        playerId: 106365
        coord: "1:1:1"
        fleet: {
            CRUISER: 1
        }
        username: "foo"
    }) {
        fleetRecord{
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
}
```

**Response example**:

```json
{
	"data": {
		"createFleetRecord": {
			"fleetRecord": {
				"datetime": "2022-10-19T13:09:53.440667-03:00",
				"fleet": {
					"Cruiser": 1
				},
				"coord": "1:1:1",
				"player": {
					"name": "Odin"
				},
				"recordedBy": {
					"username": "foo"
				}
			}
		}
	}
}
```

IMPORTANT:

The fleet input keys must match with the following keys:

```
LIGHT_FIGHTER
HEAVY_FIGHTER
CRUISER
BATTLESHIP
BATTLECRUISER
DESTROYER
DEATHSTAR
BOMBER
REAPER
PATHFINDER
SMALL_CARGO
LARGE_CARGO
COLONY_SHIP
RECYCLER
ESPIONAGE_PROBE
```