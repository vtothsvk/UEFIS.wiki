## Bearer Auth
* [Bearer auth in postman](https://learning.postman.com/docs/sending-requests/authorization/)
## ECDSA
* [ECDSA TLDR](https://en.bitcoin.it/wiki/Elliptic_Curve_Digital_Signature_Algorithm#:~:text=Elliptic%20Curve%20Digital%20Signature%20Algorithm%20or%20ECDSA%20is%20a%20cryptographic,the%20person%20that%20generated%20it.)
* [Complete ECDSA WiKi](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm)

UEFIS uses private/public keypairs generated using the **prime256v1 curve** (also known as secp256r1).
U can generate a keypair using **OpenSSL**:

```
openssl ecparam -genkey -name prime256v1 -noout -out private.pem
```
Will generate a **PEM format private key** using the prime256v1 curve.

```
openssl ec -in private.pem -pubout -out public.pem
```
Will generate a **PEM format public key** as a pair to the previously generated private key

## JWT
* [JSON web token](https://jwt.io)

**Header**:
```
{
  "alg": "ES256",
  "typ": "JWT",
  "kid": SHA256(public_key)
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