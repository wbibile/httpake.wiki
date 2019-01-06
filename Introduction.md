HttPake (Pronounced "HTTP Pack") is a HTTP authentication scheme based on PAKE (Password Authenticated Key Exchange). 
The primary motivation is to mitigate the risks of transmitting passwords and, to allow servers and clients to mutually authenticate each other, using the users password. 
  
## Features 

HttPake has the following features.

#### The password is never transmitted 
The users password or, a hash of the users password is never transmitted over the wire. This makes it nearly impossible for an attacker to carry out, static brute-force or dictionary attacks against captured data. Note that this does not prevent live attacks (brute-force or dictionary) which, 
is easily prevented by implementing some basic DoS prevention (this is not mandated by HttPake). 

Due to the reduced risk of dictionary attacks, users are free to use relatively simple passwords provided,  they're kept secret.

#### Mutual client and server authentication
Most existing authentication schemes authenticate the client (the user) however, they do not authenticate the server.
This leaves the door open for phishing attacks (fake sites that pretend to be the original site), this may lead to passwords being stolen.

In addition to server authenticating the client, in HttPake the client must authenticate the server. However if a browser based client is to authenticate the server then, it cannot do this by using hosted code (e.g. JavaScript) because, the client can't trust code hosted by an unauthenticated server.
Therefore the following method is suggested for HttPake
* Use a HttpPake enabled browser plugin (not implemented/TODO)
   * User is expected to trust this plugin (could be signed using [[PKI|https://en.wikipedia.org/wiki/Public_key_infrastructure]])   
* Instruct users that they should always use a trusted plugin to enter their password
* The site should indicate that the user is not authenticated but, should not proceed to authenticate 
* The user must manually trigger the plugin to perform authentication 

For non-browser based clients; the client software needs to be trusted by the user, this can be established by signing the software (using [[PKI|https://en.wikipedia.org/wiki/Public_key_infrastructure]]) 

Modern browsers (and other clients) authenticate servers using TLS/[[PKI|https://en.wikipedia.org/wiki/Public_key_infrastructure]]. This is not a guarantee that site you authenticated against is not fake 
because; it is possible for CA certificates to get issued for fake sites and/or, compromised certificate may not get revoked on time. This is not an issue with HttPake because, the client checks whether the server knows the users password.
    
#### Secure session Identifiers

HttPake provides secure HTTP session IDs, that is carried by all authenticated requests and responses. This allows server software to authorize/track resource usage by an authenticated client (or user).    

##  Issues
Current version of HttPake is 1.0, this is reflected in the authentication scheme name "httpake1-0". 
This version (1.0) is an alpha, intended to gather input from the community to solve issues that, was deliberately left open.


#### HttPake does not authenticate requests and responses 

After client/server are authenticated, subsequent requests and responses carry subject confirmation and signature headers. These are used primarily to secure the session ID.
However they do not authenticate the requests/responses themselves, in order to do this it is necessary to sign requests and responses.

Open questions
* Do we need to authenticate requests/responses and if yes
* What part of the request or response should be included in the signature
    * Request method 
    * Request URL
    * Response status code/line
    * Request/response headers
    * Request/response Entity body
* If the entity body is part of the signature how efficiently could a browser plugin sign and validate requests/responses

#### HttPake does not encrypt requests/responses 

The [[HttPake key|HttPake-Key]] is a 256 bit key that, could be used with a [[AES|https://en.wikipedia.org/wiki/Advanced_Encryption_Standard]] block cipher (coupled with an appropriate [[block cipher mode of operation|https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation]] such as CBC).

Data encryption is not a responsibility of a HTTP authentication scheme however, it is possible to do this therefore I would like input from the community on this matter.



