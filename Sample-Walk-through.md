<br />This walk-through covers:<br />
  1. [Project Setup](https://github.com/matthewcaperon/contactless-tls/wiki/Sample-Walkthrough#1-project-setup)<br />
  2. [Project Dependencies](https://github.com/matthewcaperon/contactless-tls/wiki/Sample-Walkthrough#2-project-dependencies)<br />
  3. [Project Files](https://github.com/matthewcaperon/contactless-tls/wiki/Sample-Walkthrough#3-project-files)<br />
  4. [CA and Client Credentials](https://github.com/matthewcaperon/contactless-tls/wiki/Sample-Walkthrough#4-ca-and-client-credentials)<br />
  5. [Smart Card Detection](https://github.com/matthewcaperon/contactless-tls/wiki/Sample-Walkthrough#5-smart-card-detection-optional-for-softcard)<br />
  6. [TLS Setup](https://github.com/matthewcaperon/contactless-tls/wiki/Sample-Walkthrough#6-tls-setup)<br />
  7. [Secure Communication](https://github.com/matthewcaperon/contactless-tls/wiki/Sample-Walkthrough#7-secure-communication)<br />
  8. [Running the Sample](https://github.com/matthewcaperon/contactless-tls/wiki/Sample-Walkthrough#8-running-the-sample)<br />

### 1. Project Setup

For this walk-through we are going to be making a very simple java application. <br />
This sample will use the software smart card library which allows any smart card to begin a TLS Connection. 

Firstly create a new java application project using the IDE of your choice.

To create a new project with NetBeans: <br />
* 'File'-> 'New Project'-> 'Java' Category -> 'Java Application' 
* Enter your project name and location and click 'finish'

Secondly download the required libraries:
- [SpongyCastle](https://rtyley.github.io/spongycastle/) Core library ([core-1.51.0.0.jar](https://github.com/matthewcaperon/contactless-tls/blob/master/libs/core-1.51.0.0.jar?raw=true))
- Contactless-TLS library ([contactless-tls.jar](https://github.com/matthewcaperon/contactless-tls/blob/master/lib-cltls/dist/contactless-tls.jar?raw=true))
- SoftCard driver ([softcard.jar](https://github.com/matthewcaperon/contactless-tls/blob/master/card-drivers/softcard/dist/softcard.jar?raw=true))

In this walk-through the libraries are saved into a created 'libs' folder in the project root directory.

<br />
******* Step Required ONLY when using a MicroKey smart card *******<br /> 
<br />Use the MicroKey java smart card IO driver instead of SoftCard driver:
- MicroKey driver ([microkeyscio.jar](https://github.com/matthewcaperon/contactless-tls/blob/master/card-drivers/microkeyscio.jar?raw=true))

******************************************************************************* <br />

### 2. Project Dependencies 

To add the libraries to a NetBeans project: <br />
Project Properties-> 'Libraries' Category-> 'Compile' Tab-> 'Add JAR/Folder'

To add the libraries to an Eclipse project: <br />
Project Properties-> 'Java Build Path' Category-> 'Libraries' Tab-> 'Add JARs...' or 'Add External JARs...'

The libraries in this sample exist within the 'libs' project folder.

Libraries added in the NetBeans IDE:

![NetBeans Library Setup](https://raw.githubusercontent.com/matthewcaperon/contactless-tls/master/images/netbeans.png?raw=true)

### 3. Project Files

An example host <https://ssl.microexpert.com> and credentials have been provided for this sample. 

Click [here](https://github.com/matthewcaperon/contactless-tls/blob/master/downloads/credentials.zip?raw=true) to download the CA and client credentials. Place them in the project root directory or a location of your choice.

The sample credentials contain 2 CA certificates, a client certificate and private key. 

If you want to setup your own host and credentials click [here](http://linuxconfig.org/apache-web-server-ssl-authentication) for a reference to help setup your own host enabled with SSL/TLS using the web server [Apache](https://httpd.apache.org/) and using [OpenSSL](http://www.openssl.org/) to create the credentials.
<br />

The project root directory with a NetBeans project: 

* /src
* /libs
* /nbproject
* build.xml
* manifest.mf
* ca1.crt
* ca2.crt
* client.crt
* client.key

### 4. CA and Client Credentials

Next load in the credential files. Each CA certificate is read into a multidimensional byte array (list). The client certificate and key file path are stored as java File objects.

        File caCertFile1   = new File("ca1.crt"); 
        File caCertFile2   = new File("ca2.crt");
        byte[][] trustedCerts = new byte[2][];
        
        trustedCerts[0] = Files.readAllBytes(caCertFile1.toPath());
        trustedCerts[1] = Files.readAllBytes(caCertFile2.toPath());
  
        File clientCertFile = new File("client.crt"); 
        File clientKeyFile = new File("client.key");

The file bytes of the CA certs, client cert and key paths are used as part of the TLS Setup.
Modify the file paths, if your credentials exist in a different location to the project root.

### 5. Smart Card Detection (Optional for SoftCard)

This step in SoftCard mode is optional and is used for a demo, where any smart card can trigger the establishment of the TLS Connection.<br />

Use javax smart card IO library to select the terminal and wait for card. 

    TerminalFactory factory = TerminalFactory.getDefault();
    List<CardTerminal> terminals = factory.terminals().list();
    CardTerminal selectedTerminal = terminals.get(0);
    selectedTerminal.waitForCardPresent(10000);
   
    if(!selectedTerminal.isCardPresent()){
        System.out.println("Card not found");
        return;
    }

Wait up to 10 seconds then check if a card it present. The card will be read from the first available reader.

### 6. TLS Setup

    Smartcard smartcard = new SoftCard(Files.readAllBytes(clientKeyFile.toPath()), 
                                       Files.readAllBytes(clientCertFile.toPath()));

The software library performs the functionality that would normally be carried out by a real MicroKey smart card. As such the Software Smart Card requires the client certificate and private key files. 
<br /><br />
******* Step Required ONLY when using a MicroKey smart card *******

Use the MicroKey class instead of SoftCard class.<br /> 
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

### 7. Secure Communication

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

### 8. Running the Sample

Use your IDE to add necessary java imports (Alt+Return NetBeans)/(Hover mouse Eclipse).

Finally handle the exceptions by surrounding with try-catch or add a throws signature to main.

Your sample is now complete.

When the project is built and run, the expected response body is the HTML heading "Secure Area".