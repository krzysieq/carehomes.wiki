# Telecare Client RESTful API
This page specifies the RESTful API used to communicate between the Telecare Client (Dashboard) app and the administration server.

## Overview
The front-end of the Telecare Client app is a single-page web application implemented using AngularJS. This application should communicate with the administration server through an API.

## Specification
### Content format
Content body should be sent as `application/json` and use the default encoding, UTF-8.

### Security
All communication should be served through HTTPS. Some form of authentication must be implemented.

### API methods
A _thing_ here has the same meaning as in the Microsoft HealthVault reference -- it can refer to health tracking, environmental sensor or background information data types.

This is a read-only API.

Resource                             | Method | Description
-------------------------------------|--------|------------
`/participants`                      | GET    | Gets a full list of participants
`/participants/<guid>`               | GET    | Gets information about a participant
`/participants/<guid>/things`        | GET    | Gets a full list of things associated with a participant
`/participants/<guid>/things/<thing>`| GET    | Gets detailed information about a thing

### JSON format specification

#### Participant
````json
{
    "id": "d3c9bb26-5073-4000-a9c6-63b028ea2fe7",
    "firstName": "Dorothy",
    "lastName": "Drake",
    "dob": "1945/08/30",
    "gender": "female"
}
````

#### Participants
````js
[
    <participant>,
    <participant>,
    ...
    <participant>
]
````

#### Thing
````json
"steps": [{
    "time": "2015-02-24T00:00:00.000Z",
    "count": 5923
}, {
    "time": "2015-02-25T00:00:00.000Z",
    "count": 8254
}]
````

#### Things
````js
{
    <thing>,
    <thing>,
    ...
    <thing>
}
````

#### Full list of supported things
````js
{
    // Health tracking types

    "weight": [{
        "time": "2015-03-03T01:08:29.546Z",
        "value": 67
    }],

    "steps": [{
        "time": "2015-03-03T00:00:00.000Z",
        "count": 9875
    }],

    "bodyTemperature": [{
        "time": "2015-03-03T01:08:29.546Z",
        "value": 36.5
    }],

    "bodyOxygen": [{
        "time": "2015-03-03T01:08:29.546Z",
        "value": 0.97
    }],

    "bloodPressure": [{
        "time": "2015-03-02T07:14:25.854Z",
        "systolic": 123,
        "diastolic": 68
    }, {
        "time": "2015-03-03T01:08:29.546Z",
        "systolic": 134,
        "diastolic": 90
    }],

    // Environment-related types

    "ambientTemperature": [{
        "time": "2015-03-03T01:08:29.546Z",
        "value": 22.4
    }],

    "humidity": [{
        "time": "2015-03-03T01:08:29.546Z",
        "value": 40
    }],

    "carbonMonoxide": [{
        "time": "2015-03-03T01:08:29.546Z",
        "status": "ok"
    }],

    "smoke": [{
        "time": "2015-03-03T01:08:29.546Z",
        "status": "ok"
    }],

    // Background information types

    "conditions": [{
        "text": "High blood pressure"
    }],

    "allergies": [{
        "text": "Animal"
    }],

    "medications": [{
        "text": "Ibuprofen"
    }]
}
````