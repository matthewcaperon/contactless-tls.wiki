The diagram below shows the library components used within the contactless-TLS solution.

![CL-TLS library and dependent components](https://raw.githubusercontent.com/matthewcaperon/contactless-tls/master/docs/Diag2.png)

Your Application will need to import at least three java libraries. 

Firstly the [SpongyCastle](https://rtyley.github.io/spongycastle/) library (core-1.51.X.X.jar) this provides various dependent  Cryptographic API's and manages the TLS protocol.

Secondly the Contactless-TLS library (cltls.jar). This library contains the custom Smartcard TLS Client, which is a extension of the Default TLS Client within the SpongyCastle package. This custom Smartcard TLS Client directs private key requests during authentication to a smartcard driver. 

 