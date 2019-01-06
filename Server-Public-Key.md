The "H-Public-Key" response headers (server public keys) are obtained using the following method.

This header includes all public components shared by the server, as part of the Diffie-Hellman exchange. This includes the following components. 
* Prime modulus 'p' 
    * Randomly generated large prime
    * Note that HttPake does not define the size of the prime modulus (2048 bit is recommended) 
* Generator 'g'
    * That is ````(g^k)%P```` (where k∈ℕ+) is a cyclic generator of units of P 
        * Where the units of natural number 'n' is defined as 
              ````
              U(n)≡{x∈ℕ+|x<n|gcd(x,n)=1}
              ````
        * For a prime number
              ````
                  U(p)≡{1,2,3,..., p-1})
              ````

* Servers shared value 'A' 
    ```
     a = servers secret.
     A = ((g^a)%p)   
    ```
These values are encoded as follows 
```
pEncoded= base64StringOf(bigEndianBytesOf(p))
gEncoded= base64StringOf(bigEndianBytesOf(g))
AEncoded= base64StringOf(bigEndianBytesOf(A))
```
And the H-Public-Key response header is computed as follows 
```
H-Public-Key: ${pEncoded}_${gEncoded}_${AEncoded}
```
Example:
```
H-Public-Key: AOjVC0yGtjsV/4xm6qfu00vub/jwPJeExgXJM/MqHS6r4mMWNDGSITSMrXzPjZZbiTeN5iGi3lxFJZ6LK15l70kBMFEMhpmUz9ZKXPbScsvPqzDpGXHAJhfiYRvj3IVE28t6XMcwoxzdkb11HyIFt1dvratxsg9AZpLlXKtNN5r9G2h/7chy06rq6oWL4eGuxImkUZVtFcbGDoayF7v9GTSeIlJbigjMScMrax+ISttWLX/YT0ReCL2z3Lr6OWodo0oo2iPNHv8ZEEifv1uma/UHV6kNoW4MLGujMIgjYaRFvf7/OJ8u8F4RRnIRUpZif9UjCcaG65TcRFvVxQ4QuEs=_AN+9dfSUF1KR57pRQVjZE8kfXOm5fVqcb+zMXMmoBaucXUTBkU2NexedPdRqX5zx/wYQW6pXTGF/Lw3j4sHES96QERN2XN2EzqNGB1U8q6EXXG+GJsIwuIXD+aGynon5r/GvSVxZklrKwJQ/tLweTgpQGCrLIT7w8qk1Fl8nRYf9X20UAzf9fvrIvXp2Pns4inhM053Pu7zEoerw6VqSgHvHKKE2MW2+ICrjXnWNF4oDrDHJa0E9Fgv4cNqwlX/kgezHnHKOOJzMxX3PD7k8iGvDcoKIvt+1kf17VFL+9gfhY9jfsoUB4lqeqy+29OCOT8eIpqHsG1I7QZ2+uSKMJCI=_V2s2R/stCU4KQ3Gl5ru2S/stCtH6vb7KM9xHSRyq3OAeUvv/HfiQVN78paJwnlBrZ2tOVIc8GVnlsspWdhWCkEmE+T7V/ouJrMInhv0UYGFlnH425CcRrH63ZtlR6yoBmUF3yZCfbUvMaTi5D5OpnbcKNQjPkkFOjwbKhsM0T3RdNZHgT+evUwrsiP+ubpDp+z6A1puyT7q4sBdlbY1QsziXx3GJ8a/Cie0x2MAJZkkdyCKJdq2ISONDwLVUBmVwyXFCWNMfJcWAsXHKB38hmMoNRY9V8kQaEMCs95lSI7sYxFEYrqo5XHIEPSeyiiMZKw6oY7Mei9TI4aYrjcZ3pQ==
```

## Obtaining public key components 
There are number of strategies for obtaining the  public key components. No strategy is mandated by HttPake, however we will list a number of strategies here

* Generate new public key components every time a user authenticates 
   * This is CPU intensive and opens the door to DoS attacks
   * Resulting key agreement may be more secure.
* Generate new public key components on server startup 
   * Supply these components when a client is authenticating 
*  Similar to previous method, instead of generating one set of components, generate a pool of public key components 

HttPake does not recommend persisting DHE public component sets.

