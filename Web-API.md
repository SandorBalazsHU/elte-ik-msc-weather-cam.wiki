# API Documentation
<a href="https://editor.swagger.io/?url=https://raw.githubusercontent.com/SandorBalazsHU/elte-ik-msc-weather-cam/main/Documentation/WebApi/weather-cam-web-api.yaml" target="_blank">View in Swagger</a>

[View in Swagger](https://editor.swagger.io/?url=https://raw.githubusercontent.com/SandorBalazsHU/elte-ik-msc-weather-cam/main/Documentation/WebApi/weather-cam-web-api.yaml){:target="_blank"}

# JWT (JSON Web Token)
The project uses the [lcobucci/jwt](https://github.com/lcobucci/jwt) library to issue, parse and validate JWT tokens.

# Mock API

Here is the list of available endpoints:
```
├── check-data.php
├── failure
│   ├── 400.php
│   ├── 401.php
│   ├── 403.php
│   ├── 404.php
│   └── 409.php
├── get-picture-decoded.php
├── get-picture.php
├── get-stations-id-api.php
├── get-stations-measurement-one.php
├── get-stations-measurements.php
├── get-stations-storage.php
├── get-user-stations.php
├── index.php
├── post-put-user-stations.php
└── success
    ├── 200.php
    ├── 201 .php
    └── 206.php
```

Access path: `http://mock.weather.s-b-x.com/{mock_endpoint}`

Examples:
- [http://mock.weather.s-b-x.com/get-stations-measurements.php]()
- [http://mock.weather.s-b-x.com/success/200.php]()
- [http://mock.weather.s-b-x.com/check-data.php?id=123&version=beta]()

Endpoints usually start with the HTTP access method

Endpoints:
- under `success` - success messages by result code
- under `failure` - failure messages by result code
- `get-picture` - image base64 encoded as a string (AFAIK this one will be in use)
- `get-picture-decoded` - decoded jpeg image
- `get-stations-id-api` - API key of the station
- `get-stations-measurement-one` - one measurement
- `get-stations-measurements` - array of measurements
- `get-stations-storage` - storage query
- `get-user-stations`
- `index.php` - Belongs to hardware and sensor data mocking (could be reached just by [http://mock.weather.s-b-x.com]())
- `post-put-user-stations` - mocks both:
  - POST `/user/stations`
  - PUT `/user/stations/{station_id}`