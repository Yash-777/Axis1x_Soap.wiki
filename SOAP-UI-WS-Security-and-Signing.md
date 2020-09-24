#### [Sending HTTPS Requests](https://www.soapui.org/docs/functional-testing/sending-https-requests/)

The HTTPS protocol provides a protected connection between a client and the server by using a security layer (TLS/SSL).

The client requests a certificate from the server to verify the server’s identity. The server in its turn may also request a certificate from the client. In SoapUI, you can specify a certificate for outgoing requests.

> Use the Client Certificate for One Request

Double-click the project node. Open the WS-Security Configuration tab and switch to the Keystores tab.

![](https://www.soapui.org/soapui/media/images/stories/functionaltesting/ssl/added-keystore.png)

#### [WS-Security](https://www.soapui.org/docs/security-testing/ws-security-settings/)

Security Configurations: `Keystores and Certifications` and `Incoming and Outgoing WS-Security Configuration`

> Signature	 : Signs outgoing message content. Specify which Keystore to use and the desired alias/password


> Encryption : Encrypts outgoing message content. Specify which Keystore to use and the desired alias/password

![](https://github.com/Yash-777/Axis1x_Soap/blob/master/SOAP%20WS.png?raw=true)

**NOTE**: Before Sending Request add these handlers to the Request. [`How To Authenticate SOAP Requests in SoapUI`](https://www.soapui.org/docs/soap-and-wsdl/authenticating-soap-requests/)

To manage authorizations in the request:

Open the XML editor for the needed request. Open the Auth panel.

In the Authorization drop-down list, select Add New Authorization. In the subsequent Add Authorization dialog, select an authorization type. as `Basic`. Form their select the Outgoing/Incoming WSS.

Outgoing WSS	-	Specifies the project-level outgoing WS-Security configuration to use in this request.
Incoming WSS	-	Specifies the project-level incoming WS-Security configuration to use for incoming responses

![](https://github.com/Yash-777/Axis1x_Soap/raw/master/SOAP%20WS%20Add%20Authorization.png)

