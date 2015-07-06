### AnyCard Driver (anycardXXXX.jar)

The AnyCard driver is only used to simulate contactless TLS solution without having a MxKey smartcard.

Cryptographic functions used during authentication are done in software, but the software deliberately waits for 'Any' contactless smartcard to come within the readers field.

The client key and certificate are provided during instantiation. 

The AnyCard driver comes in two flavors.

##### Smartcardio (anycardscio.jar) 
For Desktop Java Applications, using a PC/SC compatible reader.  

##### Android NFC (anycardanfc.jar)
For Android Applications, with NFC capability.

### MX Key driver (mxkeyXXXX.jar)

