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
------------------------------------|--------|------------
`/participants`                     | GET    | Gets a full list of participants
`/participants/123`                 | GET    | Gets information about a participant
`/participants`                     | POST   | Creates a new participant. A successful request should redirect to the newly created resource
`/participants/123`                 | PUT    | Updates information about a participant
`/participants/123`                 | DELETE | Deletes a participant
`/participants/123/devices`         | GET    | Gets a full list of devices associated with a participant (both activated and not activated)
`/participants/123/devices/456`     | POST   | Requests API activation for a device
`/participants/123/devices/4561`    | DELETE | Requests API deactivation for a device
