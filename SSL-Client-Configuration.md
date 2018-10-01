In order to establish an encrypted, secure connection over SSL/TSL (AKA HTTPS) the 
client program connecting to the server must have access to a trusted copy of the 
server's security certificate. In the simplest case the certificate can be manually 
downloaded from the server and stored in a local trustStore. Clients connecting to 
the server use this certificate to validate the identity of the server they are 
connecting to.  Full discussion of the JSSE library, including 
[creation of a trusted keystore](https://docs.oracle.com/javase/8/docs/technotes/guides/security/jsse/JSSERefGuide.html#CreateKeystore), is provided within [JSSE Reference Guide](http://docs.oracle.com/javase/8/docs/technotes/guides/security/jsse/JSSERefGuide.html). 


Briefly,

 * download server certificate from the server
 * use Java keytool to create a keystore containing the downloaded certificate
 * provide information about location of the keystore to the Java JRE executing the client program
