Both ECDSA signature and JWT token generation can be handled by the [mbedTLS](https://tls.mbed.org/api/index.html) library included in the arduino core for esp32.

## base64url
Same as base64 u just substitute the following characters:
* '+' -> '-'
* '/' -> '_'
* '=' -> '\0'

## Signature generation
![Image of Signature generation](https://i.ibb.co/G3JbxBB/signature.png)

## JWT generation
![Image of JWT generation](https://i.ibb.co/Gd1G0D1/jwt.png)