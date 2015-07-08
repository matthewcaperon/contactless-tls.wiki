## The TLS Session

The TLS Session is a secure connection between a client and a server.
The TLS protocol uses both public-key and symmetric-key cryptography. Public-key cryptography is used while the handshake and key exchange takes place, allowing sensitive key generation data to be sent securely between the client and server. During the handshake the client authenticates the server certificate and the server authenticates the client certificate (If required by server). Once the session keys have been created the session begins. The session keys are symmetric keys, these are suited for faster encryption and decryption operations. 

<br />
**TLS Session with a Java application using the Contactless-TLS solution**
<br />
<br />
![TLS Diagram](https://github.com/matthewcaperon/contactless-tls/blob/master/images/tls.png)
<br />

**TLS Cipher Suite**

TLS_RSA_WITH_AES_128_CBC_SHA 

This is an example cipher suite showing the algorithms used in the secure connection.

* RSA - Protect information required to create shared keys (Key exchange)

* AES_128_CBC - Provided 128-bit key encryption to the messages exchanged between client and server (Encryption)

* SHA - Generate message hashes and signatures to ensure the integrity of a message (message authentication)

The Smart Card is used at the Key Exchange stage of the handshake to create the session key. 
