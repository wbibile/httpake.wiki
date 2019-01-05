The HTTPake Key is a 256 bit key used for signing subject confirmations.

## HttPale key generation

The client and server must independently arrive at the same HttPake key. 
To do this it must have access to the following server components or client components.

* prime modulus 'p'
* generator 'g '
* And the public value of the other entity 'Y' 
   * if the other entity is the server, 'Y' is referred to as 'A' and
   * if the other entity is the client, 'Y' is referred to as 'B'
* and the secret value of this entity 'x'
   * if this entity is the server, 'x' is referred to as 'a' and
   * if this entity is the client, 'x' is referred to as 'b' 
* transformed password 't'
   * 't' is an array of bytes obtained after applying the [[password transformation|Password-Transformation]]

### Generate the Diffie-Hellman shared secret
The shared secret is an array of bytes independently computed by the client and server, by applying the following formula
````
$dheSecret=(Y^x)%P
````
### Derive the HttPake key
The key is derived by using HMAC-SHA256 as a key derivation function.
This function has two parameters 
* HMAC key: This is set to the transformed password 't'
* HMAC data: This is the Diffie-Hellman shared secret  

### Obtaining client  components
When the client receives the [[server public key header |Overall-Operation#server-responds-with-the-public-key]], 
it is in the following format  (See also [[server public key|Server-Public-Key]])
````
H-Public-Key: ${pEncoded}_${gEncoded}_${AEncoded}
````

client is able to extract 'p', 'g' and 'A' ('Y') from the header as follows
````
$p=bytesAsBigEndienUnsignedInteger(base64ToBytes(pEncoded))
$g=bytesAsBigEndienUnsignedInteger(base64ToBytes(gEncoded))
$A=bytesAsBigEndienUnsignedInteger(base64ToBytes(AEncoded))
````

The client must generate the secrete value 'b' ('x') as part of generating the [[ Client Public Key]].

Lastly the client must obtain the users password and, apply the [[password transformation|Password-Transformation]] sent by the server as part of the [[server challenge|Overall-Operation#server-challenge]], to obtain the transformed password 't'.

### Obtaining server components 
The server generates or use pre-generated values of p, g, a. B is obtained when the client issues a request to [[send the client public key|Overall-Operation#client-sends-public-key]]. The public key request header sent by the client contains the encoded 'B' ('Y') value.
````
H-Public-Key: ${BEncoded}
````
This value is decoded as follows 
````
$B=bytesAsBigEndienUnsignedInteger(base64ToBytes(BEncoded))
````