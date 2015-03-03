# Internal Admin RESTful API
This page specifies the RESTful API used to communicate between the front- and back-end of the Telecare Administration app.

## Overview
The front-end of the Telecare Administration app is a single-page web application implemented using AngularJS. This application should communicate with the administration server through an API.

## Specification
### Content format
Content body should be sent as `application/json` and use the default encoding, UTF-8.

### Security
All communication should be served through HTTPS. Some form of authentication must be implemented.

### API methods

Resource                            | Method | Description
-------------------------------------|--------|------------
`/participants`                      | GET    | Gets a full list of participants
`/participants/<guid>`               | GET    | Gets information about a participant
`/participants`                      | POST   | Creates a new participant. A successful request should redirect to the newly created resource
`/participants/<guid>`               | PUT    | Updates information about a participant
`/participants/<guid>`               | DELETE | Deletes a participant
`/participants/<guid>/devices`       | GET    | Gets a full list of devices associated with a participant (both activated and not activated)
`/participants/<guid>/devices/<guid>`| POST   | Requests API activation for a device
`/participants/<guid>/devices/<guid>`| DELETE | Requests API deactivation for a device

### JSON format specification

#### Participant
````json
{
    "id": "d3c9bb26-5073-4000-a9c6-63b028ea2fe7",
    "firstName": "Dorothy",
    "lastName": "Drake",
    "dob": "1945/08/30",
    "enrollmentDate": "2015/01/09",
    "activated": true,
    "activationCode": "JKMF-YXMQ-NFKN-YKGN-XNVQ",
    "secretQuestion": "Favourite food",
    "secretAnswer": "Pizza"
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

#### Device
````json
{
    "id": "41c7650e-96fd-4745-a7da-7ff6c07ef7da",
    "vendor": "Nest",
    "picture": "http://picture-store.com/path/nest.png",
    "sensors": [{
        "name": "Thermostat",
        "status": 2
    }, {
        "name": "Protect",
        "status": 1
    }],
    "authorised": true
}
````
Status code | Description
------------|------------
0           | Not connected (API not authorised)
1           | Connection error (API authorised but cannot connect to the device)
2           | Connected (API authorised and can communicate with the device)

#### Devices
````js
[
    <device>,
    <device>,
    ...
    <device>
]
````
