All the relevant requests are found in the **LogHub API FIE** collection under the **Device** folder

## Device registration
**POST *create device***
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
## Event creation

## Event