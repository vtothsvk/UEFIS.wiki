## Bearer Token Auth
* [Bearer auth in postman](https://learning.postman.com/docs/sending-requests/authorization/)
## ECDSA
* [ECDSA TLDR](https://en.bitcoin.it/wiki/Elliptic_Curve_Digital_Signature_Algorithm)
* [Complete ECDSA WiKi](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm)

UEFIS uses private/public keypairs generated using the **prime256v1 curve** (also known as secp256r1).

U can generate a keypair using **OpenSSL**:

```
openssl ecparam -genkey -name prime256v1 -noout -out private.pem
```
generates a **PEM format private key** using the prime256v1 curve

```
openssl ec -in private.pem -pubout -out public.pem
```
generates a **PEM format public key** as a pair to the previously generated private key

## JWT
* [JSON web token](https://jwt.io)

**Header**:
```
{
  "alg": "ES256",
  "typ": "JWT",
  "kid": std::hex << SHA256(public_key) /* SHA256 hash of the public key in hex */
}
```

**Claim**:
```
{
  "sub": Serial_number,
  "iat": issued_at_timestamp,
  "exp": expiring_at_timestamp
}
```

**Signature**:
```
ECDSASHA256(base64url(Header).base64url(Claims))
```

**Resulting JWT**:
```
base64url(Header).base64url(Claims).base64url(Signature)
```

**eg.**:
```
eyJhbGciOiAiRVMyNTYiLCAidHlwIjogIkpXVCIsICJraWQiOiAiNTY2MDY3MzA1OWUyMTM5ZjFjMTI2NGE4MmJlNjE2OTlhMzE2NjgxYTFmMDU0YjY0ZDkyYTk0ZjE1YjYxNjRiYyJ9.eyJpYXQiOiAxNjA2MTI5NTcwLCJleHAiOiAxNjA2MTI5ODcwLCAic3ViIjogImFhZmZjY2ZmZWUzNWFlOTIifQ.NCzVqWh_pmT7CDnIIaXlP_9-lUCNS2bns5eivaF_WBUzHucRrUglAIblZredT6timUs2uUF74PFTGnq-31TZpg
```

Public key for verification:
```
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEZ1pxQJSJTyTCiO/xVnSgBD2ie2Ow
zVmlf/GpsvizFVFU0FarhWlASvFAh2NjC6HwuID31jTU1xfzb3ZfKbwJmQ==
-----END PUBLIC KEY-----
```

**Using the attached script to generate a jwt**

Edit the **deviceSerialNumber** in **index.js**
```JS
var deviceSerialNumber = "aaffccffee35ae92"
```

inside the **jwt_script** directory run the **index.js** script (using any js runtime environment, eg: [Node.js](https://nodejs.org/en/)):
```
node index.js
```

eg.:
```
C:\Users\epic_\Desktop\FEI\bunch of codes\jwt_script>node index.js
myArgs:  []
SN: aaffccffee35ae92
SIGN: 5660673059e2139f1c1264a82be61699a316681a1f054b64d92a94f15b6164bc
JWT: eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6IjU2NjA2NzMwNTllMjEzOWYxYzEyNjRhODJiZTYxNjk5YTMxNjY4MWExZjA1NGI2NGQ5MmE5NGYxNWI2MTY0YmMifQ.eyJpYXQiOjE2MDYyMjk5MDMsImV4cCI6MTYwNjMxNjMwMywic3ViIjoiYWFmZmNjZmZlZTM1YWU5MiJ9.8TpkcC4FAlP4grypdPtHSwB-CNwD4mfvdvTvaB5qLoGE6nv0RLbWNG2Q6pYSiUVAIYEZWPCHZRULzxPByYYFxw

C:\Users\epic_\Desktop\FEI\bunch of codes\jwt_script>
```