All the relevant requests are found in the **LogHub API FIE** collection under the **Device** folder

## Device registration
**POST *create device***
```JSON
{
	"MacAddress": str(6B hexa mac addr),
	"SerialNumber": str(device serial number),
	"PublicKey": str(PEM format public key),
	"KeySignature": str(hash of the public key),
	"Interval": 1, 
	"Config": {
	}
}
```
## Event creation

## Event