# Api point documentation

## Pressure
### Get all values
Url: /pressures<br>
Method: GET<br>
Authorization: NONE<br>
Body: NONE<br>

### Get last value
Url: /pressures/latest<br>
Method: GET<br>
Authorization: NONE<br>
Body: NONE<br>

### Insert value to database
Url: /pressures<br>
Method: POST<br>
Authorization: Token<br>
Header: [„Authorization“ => „Bearer (example token)“]<br>
Body: [„pressure“ => „(value INTEGER)“]<br>

## Temperature
### Get all values
Url: /temperatures<br>
Method: GET<br>
Authorization: NONE<br>
Body: NONE<br>

### Get last value
Url: /temperatures/latest<br>
Method: GET<br>
Authorization: NONE<br>
Body: NONE<br>

### Insert value to database
Url: /temperatures<br>
Method: POST<br>
Authorization: Token<br>
Header: [„Authorization“ => „Bearer (example token)“]<br>
Body: [„tempreature“ => „(value INTEGER)“]<br>

## Wind
### Get all values
Url: /winds<br>
Method: GET<br>
Authorization: NONE<br>
Body: NONE<br>

### Get last value
Url: / winds /latest<br>
Method: GET<br>
Authorization: NONE<br>
Body: NONE<br>

### Insert value to database
Url: / winds<br>
Method: POST<br>
Authorization: Token<br>
Header: [„Authorization“ => „Bearer (example token)“]<br>
Body: [„speed“ => „(value INTEGER)“, „direction“ => „(value STRING)“]<br>

## Station Value
### Get all values
Url: /stationValue<br>
Method: GET<br>
Authorization: NONE<br>
Body: NONE<br>

### Insert value to database
Url: /stationValue<br>
Method: POST<br>
Authorization: Token<br>
Header: [„Authorization“ => „Bearer (example token)“]<br>
Body: [„volt“ => „(value INTEGER)“]<br>

## Photo
### Get all values
Url: /photo/all<br>
Method: GET<br>
Authorization: NONE<br>
Body: NONE<br>

### Get last value
Url: /photo<br>
Method: GET<br>
Authorization: NONE<br>
Body: NONE<br>

### Insert value
Url: /photo/save<br>
Method: POST<br>
Authorization: Token<br>
Header: [„Authorization“ => „(Static token in ENV)“]<br>
Body: [„metaInfo“ => „(value STRING)“, „photo“ => „(example file)“]<br>

## Setting
### Get all values
Url: /stationValue<br>
Method: GET<br>
Authorization: Token<br>
Header: [„Authorization“ => „Bearer (example token from OAuth)“]<br>
Body: NONE<br>
