# vCar API Documentation

## Authorization
All commands must be authorized with a bearer token associated with an email.

## POST /api/v1/register
Get an email linked auth token

### Request Payload
```
{
    "email": <user email>,
    "password": <user password>,
    "token": <auth token> (Optional)
}
```

### Response Payload
```
{
	"token": <new auth token>
}
```

## POST /api/v1/vehicles
Register a new vehicle on the server. Each email is limited to 5 vehicles.

### Request Payload
```
{
	"email": <user email>,
	"token": <auth token>,
	"type": <vehicle type>
}
```

### Response Payload
```
{
	"vid": <vehicle id>
}
```

## GET /api/v1/vechicles/{vid}
Get the state of a vehicle

## UPDATE /api/v1/vehicles/{vid}
Send message to vehicle
