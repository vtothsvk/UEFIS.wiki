All the relevant requests are found in the **LogHub API FIE** collection under the **Device** folder

## Device registration
**POST *create device***

No auth needed for device registration
```JSON
{
	"MacAddress": "6B hexa mac addr",
	"SerialNumber": "device serial number",
	"PublicKey": "PEM format public key",
	"KeySignature": "hash of the public key",
	"Interval": 1, 
	"Config": {
	}
}
```

response example:
```JSON
{
    "deviceRegistration": {
        "Config": {},
        "Interval": 1,
        "MacAddress": "03:1F:51:F9:E0:88",
        "SerialNumber": "aaffddffef35ae92",
        "PublicKey": "MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEAY38L5fTAZwyg5yf6aCYxwsCfWNHaf9XE1Im82ParjqYvrhPKlBU732IG2G1sEGbdb4+FVlyg464R3GD6o6AKw==",
        "KeySignature": "70d64d04e3a0a6787e78f67e8318195be3605206dde9e2a84566d6811382d217"
    },
    "deviceId": "08d8908c-36d3-4352-8084-94ea01a09eee",
    "registrationKey": "80X32JEWLXNR"
}
```

**Imperative to keep *deviceId* and *registrationKey*!** 
(they are needed for the user device registration in the IS so ideally save the whole response)

## Event
**POST *add event***
* Authorisation: Bearer Token
* Token: *your_generated_jwt*

## Event type creation
Event type is created automatically by an event request on a previously unknown event type
