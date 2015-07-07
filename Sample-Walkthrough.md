### Project Setup

For this walk-through we are going to be making a very simple java application.

Firstly create a new java application project using the IDE of your choice.

Secondly add the required libraries into the project dependencies.
- [SpongyCastle](https://github.com/matthewcaperon/contactless-tls/blob/master/libs/core-1.51.0.0.jar) Core library 
- [Contactless-TLS](https://github.com/matthewcaperon/contactless-tls) library 
- [AnyCard](https://github.com/matthewcaperon/contactless-tls) driver 

Example of libraries added to the NetBeans IDE:

Finally download the test certificates and key credentials and place them in the project directory or a location of your choice. 

### Certificates and Key

Three files are required by the Software Smart Card module. They are placed in the project root directory in this example. Modify the path as required for a different location. 
* CA Certificate List

* Client Certificate
* Client Private Key 

        File caCertFile1   = new File("ca1.crt"); 
        File caCertFile2   = new File("ca2.crt");
        byte[][] trustedCerts = new byte[2][];
        
        if(caCertFile1.canRead() && caCertFile2.canRead()){
            trustedCerts[0] = Files.readAllBytes(caCertFile1.toPath());
            trustedCerts[1] = Files.readAllBytes(caCertFile2.toPath());
        } else {
            return;
        }
  
        File clientCertFile = new File("client.crt"); 
        File clientKeyFile = new File("client.key");

The file paths are used in the TLS Setup 

### Smart Card Detection

The sample uses the javax smart card IO library.

    TerminalFactory factory = TerminalFactory.getDefault();
    List<CardTerminal> terminals = factory.terminals().list();
    CardTerminal selectedTerminal = terminals.get(0);
    selectedTerminal.waitForCardPresent(10000);

The card will be read from the first available reader.

### TLS Setup

    Smartcard smartcard = new SoftCard( 
                    Files.readAllBytes(clientKeyFile.toPath()), 
                    Files.readAllBytes(clientCertFile.toPath()));

    // For MicroKey Card
    //Microkey smartcard = new Microkey(terminals.get(0));

    // Generate Random Number
    SecureRandom secureRandom = new SecureRandom();

    String host = "sitea.tibado.com";       
    Socket socket = new Socket(host, 443);

    // Setup TLS Protocol
    TlsClientProtocol tlsClientProtocol = new TlsClientProtocol(
    socket.getInputStream(), socket.getOutputStream(), secureRandom);

    SmartcardTlsClient client = new SmartcardTlsClient(host, smartcard, trustedCerts);

Attempt to establish the TLS Session:
     
    tlsClientProtocol.connect(client);

### Secure Communication

The TLS Session has now been established.
This example shows sending a HTTP GET. Additional headers could be written to the stream.

    OutputStream output = tlsClientProtocol.getOutputStream();
    String reqHeader = "GET /info HTTP/1.1\r\nHost: " + host + "\r\nConnection: close\r\n\r\n";
    output.write(reqHeader.getBytes("UTF-8"));

The HTTP response is read as an InputStream

    InputStream input = tlsClientProtocol.getInputStream();
    System.out.println(convertStreamToString(input));

Stream to String function:

    static String convertStreamToString(java.io.InputStream is) {
      java.util.Scanner s = new java.util.Scanner(is).useDelimiter("\\A");
      return s.hasNext() ? s.next() : "";
    }