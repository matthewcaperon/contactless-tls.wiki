### Project Setup

For this walk-through we are going to be making a very simple java application. <br />
This sample will use the Software Smart Card library which allows any Smart Card to establish a TLS Connection. 

Firstly create a new java application project using the IDE of your choice.

Secondly add the required libraries into the project dependencies:
- [SpongyCastle](https://github.com/matthewcaperon/contactless-tls/blob/master/libs/core-1.51.0.0.jar) Core library 
- [Contactless-TLS](https://github.com/matthewcaperon/contactless-tls) library 
- [SoftCard](https://github.com/matthewcaperon/contactless-tls) driver 

<br />
******* Step Required ONLY when using a MicroKey smart card *******<br /> Use the MicroKey driver instead of SoftCard driver:
- [MicroKey](https://github.com/matthewcaperon/contactless-tls/blob/master/card-drivers/mxkeyscio.jar) driver <br /><br />

To add the libraries to a NetBeans project: <br />
Project Properties-> 'Libraries' Category-> 'Compile' Tab-> 'Add JAR/Folder'

To add the libraries to an Eclipse project: <br />
Project Properties-> 'Java Build Path' Category-> 'Libraries' Tab-> 'Add JARs...' or 'Add External JARs...'

The libraries in this example exist within the 'libs' project directory.

Libraries added in the NetBeans IDE:

![NetBeans Library Setup](https://raw.githubusercontent.com/matthewcaperon/contactless-tls/master/images/netbeans.png)

Finally download the test certificates and key credentials and place them in the project directory or a location of your choice. 

### Certificates and Key

Three files are required by the Software Smart Card module. They are placed in the project root directory in this example. Modify the path as required for a different location. 
* CA Certificate List

* Client Certificate
* Client Private Key 

An example host using SSL/TLS and the required credentials have been provided for purposes of this walkthrough. 

Click [here](http://linuxconfig.org/apache-web-server-ssl-authentication) for a reference to help setup your own host enabled with SSL/TLS using the web server [Apache](https://httpd.apache.org/) and using [OpenSSL](http://www.openssl.org/) to create the credentials.
<br />
<br />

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

In SoftCard mode any card present at the selected terminal will begin the TLS Session.

    Smartcard smartcard = new SoftCard( 
                    Files.readAllBytes(clientKeyFile.toPath()), 
                    Files.readAllBytes(clientCertFile.toPath()));
<br /><br />
******* Step Required ONLY when using a MicroKey smart card *******<br /> 
Use the MicroKey smart card instead of SoftCard smart card.<br /> 
 The selected terminal is provided to the MicroKey smart card. The MicroKey driver also needs to be added as a project dependency.

    // For MicroKey Card
    Microkey smartcard = new Microkey(selectedTerminal);

<br />

The software library performs the functionality that would normally be carried out by a real MicroKey smart card. As such the Software Smart Card requires the client certificate and private key files. 

    // Generate Random Number
    SecureRandom secureRandom = new SecureRandom();

    String host = "ssl.microexpert.com";       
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
    String reqHeader = "GET /info HTTP/1.1\r\n" + 
                       "Host: " + host + "\r\n" +
                       "Connection: close\r\n\r\n";
    output.write(reqHeader.getBytes("UTF-8"));

The HTTP response is read as an InputStream

    InputStream input = tlsClientProtocol.getInputStream();
    System.out.println(convertStreamToString(input));

Stream to String function:

    static String convertStreamToString(java.io.InputStream is) {
      java.util.Scanner s = new java.util.Scanner(is).useDelimiter("\\A");
      return s.hasNext() ? s.next() : "";
    }

Your Sample is now complete.