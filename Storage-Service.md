## Storage Service Endpoints

**GET /storeservice/getPicture**
<br/>https://morning-lake-2272.herokuapp.com/storeservice/getPicture
* **Description** <br/>_It return back the URL of an "happy" and motivational picture._
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 204
* **Sample Response** <br/>
```json
{
  "picture_url": "https://scontent.cdninstagram.com/hphotos-xpa1/t51.2885-15/s320x320/e35/1515532_154859794886555_1505197679_n.jpg"
}
```

<br/>
<br/>
**GET /storeservice/getQuote**
<br/>https://blooming-taiga-5051.herokuapp.com/adapter/getQuote
* **Description** <br/>_It returns back a motivational phrase_
* **Format**
 * **Content-Type** application/json
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 204
* **Sample Response** <br/>
```json
{
  "quote": "We don't get hired to make pretty things or win design awards. We get hired to solve business problems.   "
}
```

<br/><br/>
**GET /storeservice/personList**
<br/>https://blooming-taiga-5051.herokuapp.com/adapter/personList
* **Description** <br/>_It returns back the basic information of all the person into the database_
* **Format**
 * **Content-Type** application/json
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 204
* **Sample Response** <br/>
```json
{
  "people": {
    "person": [
      {
        "username": "Tiziano92",
        "email": "tiziano.antico@gmail.com",
        "birthdate": "1992-04-13 00:00:00",
        "lastname": "Antico",
        "firstname": "Tiziano",
        "idPerson": 1
      },
      {
        "username": "marco156",
        "email": "rossi.marco@hotmail.it",
        "birthdate": "1945-01-01 00:00:00",
        "lastname": "Rossi",
        "firstname": "Marco",
        "idPerson": 2
      },
      {
        "username": "LinDa",
        "email": "linda@yahoo.com",
        "birthdate": "1993-12-18",
        "lastname": "Verdi",
        "firstname": "Linda",
        "idPerson": 3
      }
    ]
  }
}
```

<br/><br/>
**GET /storeservice/readPerson/{personId}**
<br/>https://morning-lake-2272.herokuapp.com/storeservice/readPerson/1
* **Description** <br/>_It returns back the basic information related to a specified person_
* **Parameters**
 * idPerson - the id of the person you want to see the information
* **Format**
 * **Content-Type** application/json
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 204
* **Sample Response** <br/>
```json
{
  "person": {
    "Goals": {
      "Goal": [
        {
          "measureType": {
            "idMeasureDef": 1,
            "measureValueType": "double",
            "measureName": "weight"
          },
          "goalValue": 93,
          "idGoal": 1
        },
        {
          "measureType": {
            "idMeasureDef": 4,
            "measureValueType": "double",
            "measureName": "sleep"
          },
          "goalValue": 8,
          "idGoal": 2
        }
      ]
    },
    "username": "Tiziano92",
    "email": "tiziano.antico@gmail.com",
    "currentHealth": {
      "lifeStatus": [
        {
          "dateRegistered": "2015-12-22 00:00:00",
          "idMeasure": 1,
          "measureType": {
            "idMeasureDef": 1,
            "measureValueType": "double",
            "measureName": "weight"
          },
          "measureValue": 98
        },
        {
          "dateRegistered": "2015-12-22 00:00:00",
          "idMeasure": 4,
          "measureType": {
            "idMeasureDef": 4,
            "measureValueType": "double",
            "measureName": "sleep"
          },
          "measureValue": 6.5
        }
      ]
    },
    "birthdate": "1992-04-13 00:00:00",
    "lastname": "Antico",
    "firstname": "Tiziano",
    "idPerson": 1
  }
}
```

<br/><br/>
**GET /storeservice/readGoals/{personId}**
<br/>https://morning-lake-2272.herokuapp.com/storeservice/readGoals/1
* **Description** <br/>_It returns back the goals' information related to a specified person_
* **Parameters**
 * idPerson - the id of the person you want to see the goals' information
* **Format**
 * **Content-Type** application/json
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 204
* **Sample Response** <br/>
```json
{
  "goals": {
    "goal": [
      {
        "measureType": {
          "idMeasureDef": 1,
          "measureValueType": "double",
          "measureName": "weight"
        },
        "goalValue": 93,
        "idGoal": 1
      },
      {
        "measureType": {
          "idMeasureDef": 4,
          "measureValueType": "double",
          "measureName": "sleep"
        },
        "goalValue": 8,
        "idGoal": 2
      }
    ]
  }
}
```

<br/><br/>
**PUT /storeservice/updateGoal/{personId}**
<br/>https://morning-lake-2272.herokuapp.com/storeservice/updateGoal/1
* **Description** <br/>_It allows to update the value of a goal's measurement specified in the body. It is related to the personId. It returns back the information related to the new updated goal._
* **Parameters**
 * idPerson - the id of the person you want to update the goal's value
* **Format**
 * **Content-Type** application/json
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 400
* **Body** <br/>
```json
{
    "measureType": {
        "measureType": "weight"
    },
    "goalValue": "94"
}
```
* **Response** <br/>
```json
{
  "idGoal": 1,
  "measureType": {
    "idMeasureDef": 1,
    "measureType": "weight",
    "measureValueType": "double"
  },
  "goalValue": "94"
}
```

<br/><br/>
**PUT /storeservice/updateProfile/{personId}**
<br/>https://morning-lake-2272.herokuapp.com/storeservice/updateProfile/1
* **Description** <br/>_It allows to update the value of a life status' measurement specified in the body. It is related to the personId. It returns back the information related to the new updated life status._
* **Parameters**
 * idPerson - the id of the person you want to update the life status' value
* **Format**
 * **Content-Type** application/json
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 400
* **Body** <br/>
```json
{
    "dateRegistered": "2015-12-22 00:00:00",
    "measureType": {
        "measureType": "weight",
        "idMeasureDef": 1
    },
    "measureValue": 97
}
```
* **Response** <br/>
```json
{
  "idMeasure": 1,
  "measureType": {
    "idMeasureDef": 1,
    "measureType": "weight",
    "measureValueType": null
  },
  "dateRegistered": "2015-12-22 00:00:00",
  "measureValue": "97"
}
```