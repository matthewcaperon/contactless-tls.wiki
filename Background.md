## The TLS Session

The TLS Session is a secure connection between a client and a server. The TLS protocol uses both public-key and symmetric-key encryption. Public-key encryption is used in the handshake and key exchange. This authentication phase establishes the session and eventually creates the session encryption key. The symmetric session key is used to provide faster encryption and decryption of data. 

<br />

![TLS Diagram](https://github.com/matthewcaperon/contactless-tls/blob/master/images/tls.png)

<br />

**TLS Cipher Suite**

TLS_RSA_WITH_AES_128_CBC_SHA 

This is an example cipher suite showing the algorithms used in the secure connection.

* RSA - Protect information required to create shared keys (Key exchange)

* AES_128_CBC - Provided 128-bit key encryption to the messages exchanged between client and server (Encryption)

* SHA - Generate message hashes and signatures to ensure the integrity of a message (message authentication)

The Smart Card authentication is used in the Key Exchange stage of the handshake in creating the session encryption key. 
