The password transformation is applied to convert the password into an array of bytes, before using the password to derive the [[HttPake key|HttPake-Key]]. A transformation is necessary because most servers do not store the raw password. 
Currently defined transforms are
* Identity: Retrieves the UTF-8 bytes of the password string 
    *  Literal form 
   ```
    identity  
   ```
    * Example
    ```
         WWW-Authenticate: Httpake1-0_identity
    ```

* SHA256: Bytes returned after applying the SHA-256 hash function to the passowrd string
    *  Literal form 
   ```
    sha256  
   ```
    * Example
    ```
         WWW-Authenticate: Httpake1-0_sha256
    ```

TODO: Introduce other commonly used transforms. Decide what to do about salted hashes.