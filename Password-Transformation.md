The password transformation is applied before using the password to derive the HttPake key. A transformation is necessary because most servers do not store the raw password. 
Currently defined transforms are
* Identity: Password is not transformed
    *  Literal form 
   ```
    identity  
   ```
    * Example
    ```
         WWW-Authenticate: Httpake1-0_identity
    ```

* SHA256: Applies a SHA-256 hash, literal form "sha256".
    *  Literal form 
   ```
    sha256  
   ```
    * Example
    ```
         WWW-Authenticate: Httpake1-0_sha256
    ```

TODO: Introduce other commonly used transforms. Decide what to do about salted hashes.