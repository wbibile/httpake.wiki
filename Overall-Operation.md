The operation of this authentication scheme is presented here as a sequence of HTTP requests and responses .
In the requests and responses shown:
* Request methods and URLs are chosen arbitrarily
* A typical non 401 response code is 200, this is an arbitrary choice.
* Headers not used by HttPake are not shown 
* Wiki code segments shows a HTTP request or response
    * Text in code segment are to be interpreted literally unless a variable is used
         * Variables generally use bash variable syntax.              
              * A variable must match [[PCRE|https://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions]]:   \\$\w+|\\$\{\w+\}.              
         * Note that variables are used for convenience, they are not part of the specification
### Client issues an unauthenticated request 
    GET /some/path
### Server challenge 
Server challenges the client. And expects the client to send the user name back.
The challenge includes the authentication scheme and the [[password transformation|Password Transformation]]
* The password transformation is injected to the variable $transformation.
```
     401 Unauthorized
     WWW-Authenticate: Httpake1-0_$transformation
```    
### Client sends the user name
Client sends the user name.
* The user name is injected into the variable $userName
```
    HEAD /
    Authorization: Httpake1-0_$userName
```
### Server responds with the public key
* Pickups and stores the userName from the request and responds as follows.
* Compute the [[server public key|Server Public Key]] and inject into variable $serverPublicKey
* Compute server [[subject confirmation|Subject Confirmation]] and inject into variable $serverSubjectConfirmation
```
    401 Unauthorized    
    WWW-Authenticate: Httpake1-0
    H-Public-Key:  $serverPublicKey
    H-Subject-Confirmation: $serverSubjectConfirmation
```

### Client sends public key
* Compute [[client public key|Client Public Key]] and inject into $clientPublicKey
* Compute client [[subject confirmation|Subject-Confirmation]] and inject into variable $clientSubjectConfirmation
* Using the server public key information [[compute HttPake key| HttPake Key]]
* Compute client [[subject signature|Subject Signature]] using $clientSubjectSignature and the HttPake key
```
    HEAD /
    Authorization: Httpake1-0
    H-Public-Key: client public key
    H-Subject-Confirmation: $clientSubjectConfirmation
    H-Signature: $clientSubjectSignature
```
### Server checks and acknowledges client
The server checks the clients [[signature|Subject-Signature]] then if successful acknowledges the client.

* Compute server [[subject confirmation|Subject-Confirmation]] and inject into variable $serverSubjectConfirmation
* Using the client public key information [[compute HttPake key| HttPake Key]]
* Compute server [[subject signature|Subject-Signature]] using $serverSubjectSignature
```
    200 OK
    H-Subject-Confirmation: $serverSubjectConfirmation
    H-Signature: $serverSubjectSignature
```    
### Client checks and acknowledges server 
The client checks the servers [[signature|Subject-Signature]] and if successful acknowledges the server.
###  Authenticated requests 
The client must include the client [[subject confirmation|Subject-Confirmation]] and client [[signature|Subject-Signature]] headers.
Note that these headers currently cannot be used to authenticate the request.

* Compute client [[subject confirmation|Subject-Confirmation]] and inject into variable $clientSubjectConfirmation
* Compute client [[subject signature|Subject-Signature]] using $clientSubjectSignature
```
    H-Subject-Confirmation: client  subject confirmation 
    H-Signature: Client signature
```  
### Authenticated responses
The server must include the server [[subject confirmation|Subject-Confirmation]] and server [[signature|Subject-Signature]] headers.
Note that these headers currently cannot be used to authenticate the response. 

* Compute server [[subject confirmation|Subject-Confirmation]] and inject into variable $clientSubjectConfirmation
* Compute server [[subject signature|Subject-Signature]] using $clientSubjectSignature
``` 
    200 OK
    H-Subject-Confirmation: $serverSubjectConfirmation
    H-Signature: $serverSubjectSignature
```