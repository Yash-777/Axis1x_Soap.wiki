#### [SOAP Message](https://docs.oracle.com/cd/E19340-01/820-6767/aeqfh/index.html)

| SOAP Message Object is a tree of objects | ... |
| :-- | :-- |
| ![](https://docs.oracle.com/cd/E19340-01/820-6767/images/jax_soapOrg.gif) | SOAPMessage soapMsg;<br/>SOAPPart soapPart = soapMsg.getSOAPPart();<br/>SOAPEnvelope soapEnv = soapPart.getEnvelope();<br/>SOAPHeader soapHeader = soapEnv.getHeader(); // soapMessage.getSOAPHeader();<br/>SOAPBody soapBody = soapEnv.getBody(); // soapMessage.getSOAPBody()<br /><br/>Iterator attachments = soapMsg.getAttachments();<br/>while (attachments.hasNext()) {<br/>javax.xml.soap.AttachmentPart attachmentPart = (AttachmentPart) attachments.next();<br/>	...<br/>} |

----

> javax.net.ssl.SSLException: Received fatal alert: protocol_version  `TLS Protocol Version`

From Java [StackPost](https://stackoverflow.com/a/33494593/5081877)
On Java 1.8 default TLS protocol is v1.2. On Java 1.6 and 1.7 default is obsoleted TLS1.0. I get this error on Java 1.8, because url use old TLS1.0 (like Your - You see ClientHello, TLSv1). To resolve this error You need to use override defaults for Java 1.8.
```
System.setProperty("https.protocols", "TLSv1");
```

SOAP UI: `C:\Softwares\SoapUI\SoapUI-5.3.0\bin\` In `SoapUI-5.3.0.vmoptions` File add the following system property **`-Dsoapui.https.protocols=TLSv1.2`**. [StackPost How to change TLS version from 1.1 to 1.2 in SOAP UI](https://stackoverflow.com/questions/50412322/how-to-change-tls-version-from-1-1-to-1-2-in-soap-ui)

```vmoptions
-XX:MinHeapFreeRatio=20
-XX:MaxHeapFreeRatio=40
-Xms128m
-Xmx1000m
-Dsoapui.properties=soapui.properties
-Dsoapui.home=C:\Softwares\SoapUI-5.3.0/bin
-Dsoapui.ext.libraries=C:\Softwares\SoapUI-5.3.0/bin/ext
-Dsoapui.ext.listeners=C:\Softwares\SoapUI-5.3.0/bin/listeners
-Dsoapui.ext.actions=C:\Softwares\SoapUI-5.3.0/bin/actions
-Dwsi.dir=C:\Softwares\SoapUI-5.3.0/wsi-test-tools
-Djava.library.path=C:\Softwares\SoapUI-5.3.0/bin
-Djava.util.Arrays.useLegacyMergeSort=true
-Dsoapui.https.protocols=TLSv1.2
-splash:SoapUI-Spashscreen.png
```

-----

```
https://cdn.sstatic.net/stackexchange/img/apple-touch-icon.png
We are currently offline for maintenance
Routine maintenance usually takes less than an hour. If this turns into an extended outage, we will tweet updates from @StackStatus or post details on the status blog.

https://www.youtube.com/watch?v=XxawTgCoMFk
	https://github.com/rpbrehm/spring-ws-example/blob/master/server/src/main/java/com/mycompany/endpoint/HREndpoint.java
https://www.youtube.com/watch?v=6CCFWfmJ54A


https://github.com/coheigea/testcases/blob/master/apache/santuario/santuario-xml-signature/src/test/java/org/apache/coheigea/santuario/xmlsignature/SignatureDOMTest.java

https://github.com/DinoChiesa/ApigeeEdge-Java-WsSec-Signature
https://github.com/skat/dmr-b2b-ws-sample-client-java

https://github.com/dhval/sample-ws-security-wss4j/blob/master/doc/wss-header-sample.xml
https://github.com/Marketo/SOAP-API-Java-Client
https://github.com/DinoChiesa/Apigee-Java-WsSec-Signature-2
https://github.com/eddie-chiang/WcfDigitalSignature

http://coheigea.blogspot.com/2014/03/apache-santuario-xml-security-for-java.html
```

 * https://docs.oracle.com/cd/E65459_01/dev.1112/e65461/content/content_sign_message.html
 * https://stackoverflow.com/a/43092420/5081877
 * https://docs.oracle.com/middleware/1212/owsm/OWSMC/owsm-security-concepts.htm#OWSMC4086
 * https://www.programcreek.com/java-api-examples/?class=javax.xml.crypto.dsig.XMLSignature&method=validate
 * https://www.javacodegeeks.com/2014/03/signing-soap-messages-generation-of-enveloped-xml-signatures.html

![](https://github.com/Yash-777/Axis1x_Soap/blob/master/XML%20DSIG.png?raw=true)