* Oauth2 Talks on Authorization It does not says anything about user's identity validation. Oauth 2 Flow if given bellow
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