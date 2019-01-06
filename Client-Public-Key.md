The "H-Public-Key" request headers (client public keys) are obtained using the following method.
* Generate the client secret 'b'
* And using 'p' and 'g' values from the servers [[public key|Server-Public-Key]] 

Generate the request (client) public key header as follows
````
$B = (g^b)%p
$BEncoded= base64StringOf(bigEndianBytesOf($B))
H-Public-Key: $BEncoded
````