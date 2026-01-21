### OAuth2 Flow
* OAuth2 Talks on Authorization It does not says anything about user's identity validation. Oauth 2 Flow if given bellow
```
     +--------+                               +---------------+
     |        |--(A)- Authorization Request ->|   Resource    |
     |        |                               |     Owner     |
     |        |<-(B)-- Authorization Grant ---|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(C)-- Authorization Grant -->| Authorization |
     | Client |                               |     Server    |
     |        |<-(D)----- Access Token -------|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(E)----- Access Token ------>|    Resource   |
     |        |                               |     Server    |
     |        |<-(F)--- Protected Resource ---|               |
     +--------+                               +---------------+
```

* Identity validation is taken care by another protocol Open ID Connect which is written on top of OAuth2 and also taking care of Authentication. 
* OAuth2 Code Grant flow add extra security. In that flow code is redirect to UI but access token will only be issued once code will be submmited along with client credentials from backend. that way authorization server also validate the originator of authorization request. Where in implicit flow auth token will directly provided to UI. simple but less secure.

### About JWT

* JWT -> JSON Web Token, JWS -> Json Web Signature presentated in JWT to validate integrity of JWT. 
* JWE : Json Web Encryption used to encrypt JWT payload contents, it is used to protect sensative data so it maintains both confidentitality and integrity It is made of 5 parts (JOSE Header - meta data about encryption, JWE encryption key which is encrypted using public key, JWE Initialization vactor random value to maje cypher more unique, JWE Cypher text- payload, JWE Authentication Tag - used to maintain integrity of encrypted data ) 
* JOSE json object signing and encryption
* JWA - JSON Web algorithm used to sign and encrypt JWT  
* JWK - Json Web Key
```
{
  "kty": "RSA", - Identifies the crypto family (e.g., "RSA", "EC").
  "use": "sig", - (Public Key Use): Defines the intended use (e.g., "sig" for signature, "enc" for encryption)
  "kid": "my-rsa-key-1", - (Key ID): A unique identifier for the key, useful when an application has multiple keys.
  "n": "u4V_...", The modulus and exponent values for the RSA public key.
  "e": "AQAB" The modulus and exponent values for the RSA public key.
}
https://auth0.com/blog/demystifying-jose-jwt-family/
```
### IAM terminologies
* SSO V/S Federations: SSO Allowed login of multiple applications with in same domain using same userid and password 
* Federated Identity or Federated SSO allowed access of application based on identity validation from other trusted domain application like application login using facebook.
* Login using Facebook or other social media and getting user details also called delegated authorization, in delegated authorization social media provider controlled what user information can be shared with other users.