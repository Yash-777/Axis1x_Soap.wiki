#### [Secure Sockets Layer (SSL) Protocol Overview](https://docs.oracle.com/javase/7/docs/technotes/guides/security/jsse/JSSERefGuide.html#HowSSLWorks)

Secure Sockets Layer (SSL) is the most widely used protocol for implementing cryptography on the Web. SSL uses a combination of cryptographic processes to provide secure communication over a network.

TCP/IP Protocol Stack with SSL

| TCP/IP Layer | Protocol |
| :-- | :-- |
| Application Layer | HTTP, NNTP, Telnet, FTP, etc. |
| Secure Sockets Layer | SSL |
| Transport Layer | TCP |
| Internet Layer | IP  |
> [SSL/TLS Capabilities of Your Browser](https://clienttest.ssllabs.com:8443/ssltest/viewMyClient.html)


> [Disable TLSv1 & TLSv1.1 in Java](https://shashanksrivastava.medium.com/disable-tlsv1-tlsv1-1-in-java-8835d18fcfc0)

Tomcat Server.xml
```xml
<Connector port="7890" protocol="org.apache.coyote.http11.Http11NioProtocol" maxThreads="150" SSLEnabled="true">
    <SSLHostConfig>
        <Certificate certificateKeystoreFile="/tomcat/SSL/my-keystore" type="RSA" 
           maxThreads="150" scheme="https" secure="true"
           keystorePass="changeit" clientAuth="false" sslProtocol="TLS"
           sslEnabledProtocols="TLSv1.2" <!-- TLSv1.2,SSLv2Hello-->
        />
    </SSLHostConfig>
</Connector>
```

Java

```

```