## Overview
Football API is a JSON-based API that can be used to search a list of footballer and their country.



## Common Components

### Common Request Header
content-type: application/json


### Status Code
| Status Code | Meaning | Description  |
|---|---|---|
| 200 | OK | Request Successfully granted. |
| 201 | Created | Request successfully granted, and a new footballer were created |
| 400 | Bad Request | Your Request contains an error. |
| 404 | Not Found | The data could not be obtained. |


## Football API

### Football
* Request: GET /api/Football/footballers
* Header: 
content-type: application/json


* Response: status code 200
* Body
```
{
  "footballers": [
    {
      "id": 1,
      "footballer_name": "Cristiano Ronaldo",
      "goals_score": "807",
      "countries": "Portugal",
      "weak_foot": "Right"
    },
    ...
    ]
}
```

* Example Response:
```
{ 
  "footballers": [
    {
      "id": Integer,
      "footballer_name": String,
      "goals_score": Integer,
      "countries": String,
      "weak_foot": String
    }
  ]
}
```

### Get footballers by id

* Request: 
GET /api/Football/footballers/id/{id}

* Parameter: id (integer): identifier number of footballers.
* Response: status code 200
* Body
```
{
  "footballers": 
    {
      "id": 1,
      "footballer_name": "Cristiano Ronaldo",
      "goals_score": "807",
      "countries": "Portugal",
      "weak_foot": "Right"
    }
}
```
* Example Response:
```
{ 
  "footballers": [
    {
      "id": Integer,
      "footballer_name": String,
      "goals_score": Integer,
      "countries": String,
      "weak_foot": String
    }
  ]
}
```

### Get footballers by name

* Request: 
GET /api/Footballer/footballers/name/{name}

* Parameter: name (string): name of footballer.
* Response: status code 200
* Body
```
{
  "footballers": 
    {
      "id": 1,
      "footballer_name": "Cristiano Ronaldo",
      "goals_score": "807",
      "countries": "Portugal",
      "weak_foot": "Right"
    }
}
```
* Example Response:
```
{ 
  "footballers": [
    {
      "id": Integer,
      "footballer_name": String,
      "goals_score": Integer,
      "countries": String,
      "weak_foot": String
    }
  ]
}
```

### Add footballers
* Request: POST /api/Footballer/add_footballers
* Parameter:
```
id (Integer): identifier id of the footballer.
footballer_name (String): identifier name of the footballer.
goals_score (String): goals score of the footballer.
countries (String): countries of the footballer.
weak_foot (String): weak_foot  of the footballer.
```
* Response: status code 201
* Body
```
{"message": "Added footballer successfully!"}
```
* Example Response:
```
{"message": "String"}
```

### Update footballers
* Request: PUT /api/Football/footballers
* Parameter:
```
footballer_name (String): identifier name of the footballer.
```
* Response: status code 201
* Body
```
{"message": "Update footballer name successfully!"}
```
* Example Response:
```
{"message": "String"}
```

### Delete footballers
* Request: DELETE /api/Football/footballers/id/{id}
* Parameter:
```
id (Integer): identifier id of the footballers.
```
* Response: status code 201
* Body
```
{"message": "Deleted footballer successfully!"}
```
* Example Response:
```
{"message": "String"}
```