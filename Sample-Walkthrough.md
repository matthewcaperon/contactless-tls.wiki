### Project Setup

For this walk-through we are going to be making a very simple java application. <br />
This sample will use the software smart card library which allows any smart card to begin a TLS Connection. 

Firstly create a new java application project using the IDE of your choice.

To create a new project with NetBeans: <br />
* 'File'-> 'New Project'-> 'Java' Category -> 'Java Application' 
* Enter your project name and location and click 'finish'

Secondly download and add the required libraries into the project dependencies:
- [SpongyCastle](https://rtyley.github.io/spongycastle/) Core library ([core-1.51.0.0.jar](https://github.com/matthewcaperon/contactless-tls/blob/master/libs/core-1.51.0.0.jar?raw=true))
- Contactless-TLS library ([contactless-tls.jar](https://github.com/matthewcaperon/contactless-tls/blob/master/lib-cltls/dist/contactless-tls.jar?raw=true))
- SoftCard driver ([softcard.jar](https://github.com/matthewcaperon/contactless-tls/blob/master/card-drivers/softcard/dist/softcard.jar?raw=true))

<br />
******* Step Required ONLY when using a MicroKey smart card *******<br /> 
<br />Use the MicroKey java smart card IO driver instead of SoftCard driver:
- MicroKey driver ([mxkeyscio.jar](https://github.com/matthewcaperon/contactless-tls/blob/master/card-drivers/mxkeyscio.jar?raw=true))

******************************************************************************* <br />

### Project Files

The project root directory with a NetBeans project: 

* src
* libs
* nbproject
* ca1.crt
* ca2.crt
* client.crt
* client.key

### Project Dependencies 

To add the libraries to a NetBeans project: <br />
Project Properties-> 'Libraries' Category-> 'Compile' Tab-> 'Add JAR/Folder'

To add the libraries to an Eclipse project: <br />
Project Properties-> 'Java Build Path' Category-> 'Libraries' Tab-> 'Add JARs...' or 'Add External JARs...'

The libraries in this example exist within the 'libs' project directory.

Libraries added in the NetBeans IDE:

![NetBeans Library Setup](https://raw.githubusercontent.com/matthewcaperon/contactless-tls/master/images/netbeans.png?raw=true)


### CA and Client Credentials

Three files are required by the Software Smart Card module. They are placed in the project root directory in this example. Modify the path as required for a different location.

An example host <https://ssl.microexpert.com> and credentials have been provided for this sample. 

Click [here](https://github.com/matthewcaperon/contactless-tls/blob/master/downloads/credentials.zip?raw=true) to download the CA and client credentials. Place them in the project directory or a location of your choice.
The package contains the 2 CA certificates, a client certificate and private key. 

If you want to setup your own host and credentials click [here](http://linuxconfig.org/apache-web-server-ssl-authentication) for a reference to help setup your own host enabled with SSL/TLS using the web server [Apache](https://httpd.apache.org/) and using [OpenSSL](http://www.openssl.org/) to create the credentials.
<br />

Next we need to load in all the credentials. Each CA certificate is read into a multidimensional byte array (list). The client certificate and key file full path string is found.

        File caCertFile1   = new File("ca1.crt"); 
        File caCertFile2   = new File("ca2.crt");
        byte[][] trustedCerts = new byte[2][];
        
        trustedCerts[0] = Files.readAllBytes(caCertFile1.toPath());
        trustedCerts[1] = Files.readAllBytes(caCertFile2.toPath());
  
        File clientCertFile = new File("client.crt"); 
        File clientKeyFile = new File("client.key");

The file paths of the CA certs, client cert and key are used as part of the TLS Setup. The project root directory contains all the downloaded credentials in this example.

### Smart Card Detection

Use javax smart card IO library to select the terminal and wait for card.

    TerminalFactory factory = TerminalFactory.getDefault();
    List<CardTerminal> terminals = factory.terminals().list();
    CardTerminal selectedTerminal = terminals.get(0);
    selectedTerminal.waitForCardPresent(10000);
   
    if(!selectedTerminal.isCardPresent()){
        System.out.println("Card not found");
        return;
    }

The card will be read from the first available reader.

### TLS Setup

In SoftCard mode any card present at the selected terminal will begin the TLS Session.

    Smartcard smartcard = new SoftCard(Files.readAllBytes(clientKeyFile.toPath()), 
                                       Files.readAllBytes(clientCertFile.toPath()));

The software library performs the functionality that would normally be carried out by a real MicroKey smart card. As such the Software Smart Card requires the client certificate and private key files. 
<br /><br />
******* Step Required ONLY when using a MicroKey smart card *******

Use the MicroKey smart card instead of SoftCard smart card.<br /> 
 The selected terminal is provided to the MicroKey IO driver. 

    // For MicroKey Card
    Microkey smartcard = new Microkey(selectedTerminal);
********************************************************************************<br />

Generate a random number and setup the TLS protocol by creating a socket to the host address and passing the input and output streams. The TLSClientProtocol is responsible for managing the handshake, sending and parsing certificate messages.

    // Generate Random Number
    SecureRandom secureRandom = new SecureRandom();

    // Sample host address
    String host = "ssl.microexpert.com";       
    Socket socket = new Socket(host, 443);

    // Setup TLS Protocol
    TlsClientProtocol tlsClientProtocol = new TlsClientProtocol(socket.getInputStream(),
                                                                socket.getOutputStream(), 
                                                                secureRandom);

Setup the smart card TLS client. This is the bridge between the smart card and TLS connection. It is responsible for obtaining the client certificate from smart card, managing the cipher suites, client extensions and determining which TLS Version to use.

    SmartcardTlsClient client = new SmartcardTlsClient(host, smartcard, trustedCerts);

Attempt to establish the TLS Session:
     
    tlsClientProtocol.connect(client);

### Secure Communication

The TLS Session has now been established.
This example shows sending a HTTP GET. Additional headers could be written to the stream.

    OutputStream output = tlsClientProtocol.getOutputStream();
    String reqHeader = "GET / HTTP/1.1\r\n" + 
                       "Host: " + host + "\r\n" +
                       "Connection: close\r\n\r\n";
    output.write(reqHeader.getBytes("UTF-8"));

The HTTP response is read as an InputStream

    InputStream input = tlsClientProtocol.getInputStream();
    System.out.println(convertStreamToString(input));

Convert InputStream to String function:

    static String convertStreamToString(java.io.InputStream is) {
      java.util.Scanner s = new java.util.Scanner(is).useDelimiter("\\A");
      return s.hasNext() ? s.next() : "";
    }

The delimiter “\A” is the regex to match the beginning of the String.
<br />

### Running the Sample

Use your IDE to add necessary java imports (Alt+Return NetBeans)/(Hover mouse Eclipse).

Finally handle the exceptions by surrounding with try-catch or add a throws signature to main.

Your sample is now complete.

When the project is built and run, the expected response body is the HTML heading "Secure Area".