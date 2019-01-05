The subject signatures request/response headers are obtained using the following method.

### Obtain the subject string
The subject string (````$subjectString````) is the value of the H-Subject-Confirmation header of the current request or response.

### Obtain signing text prefix 
The signing text prefix (````$prefix````) is obtained as follows 
* The signing text prefix for responses
    ````
       $statusString=decimal response status code as a string
       $prefix = server-conf${statusString}
    ````
* The signing text prefix for requests
    ````
        $prefix=client-conf
    ````
### Obtain signing text
The signing text (````$signingText````) is obtained by concatenating ````$prefix```` and  ````$subjectString```` as follows.
````
$signingText=${prefix}${subjectString}
````

### Obtain signing bytes 
Obtain the bytes to be signed
````
$signingBytes=utf8BytesOf($signingText)
````

### Produce the signature header
Sign  ````$signingBytes```` using the [[HttPake key|HttPake-Key]] (````$httPakeKey````), by applying the HMAC_SHA256 function.
````
$signatureBytes = HMAC-SHA256(key=$httPakeKey, data=$signingBytes)
$signatureString = base64StringOf($signatureBytes)
````
And the finally the corresponding signature header is 
````
H-Signature: $signatureString
````





