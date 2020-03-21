#### [Which style of WSDL should I use?](https://www.ibm.com/developerworks/webservices/library/ws-whichwsdl/)

A WSDL document describes a web service. A WSDL binding describes how the service is bound to a messaging protocol, particularly the SOAP messaging protocol. A WSDL SOAP binding can be either a Remote Procedure Call (RPC) style binding or a document style binding. A SOAP binding can also have an encoded use or a literal use. This gives you four style/use models:

 * RPC/encoded
 * RPC/literal
 * Document/encoded
 * Document/literal

```java
package com.github.yash777;
public interface HelloWorld {
    String getHelloWorldAsString(String name);
    String getSampleText();
}
public class HelloWorldImpl implements HelloWorld {
    @Override
    public String getHelloWorldAsString(String name) {
        return "Hello World JAX-WS " + name;
    }

    @Override
    public String getSampleText() {
        return "Hello World JAX-WS  YYYY";
    }
}
```

> http://localhost:8080/Axis1x_Soap/services/HelloWorld?wsdl

Need to write post: https://stackoverflow.com/questions/33737782/axis-error-fault-failed-to-determine-deployed-service-names-nested-excepti

```
-- Generates C:\Yash\Axis1x_Soap\HelloWorld.wsdl file
C:\Yash\Axis1x_Soap>java -cp "C:/Yash/WebServices/axis-1_4/lib/*";"C:/Yash/Axis1x_Soap/build/classes/" 
   org.apache.axis.wsdl.Java2WSDL -o HelloWorld.wsdl -n urn:com.yash777.HelloWorld 
   -l http://localhost:8080/Axis1x_Soap/services/HelloWorld com.github.yash777.HelloWorld

-- Generates ServerClasses and deploy.wsdd,undeploy.wsdd
C:\Yash\Axis1x_Soap>java -cp "C:/Yash/WebServices/axis-1_4/lib/*" org.apache.axis.wsdl.WSDL2Java -o src 
   -p com.github.yash777 -s HelloWorld.wsdl

-- Register web service with axis
-- Generates C:\Yash\Axis1x_Soap\server-config.wsdd
C:\Yash\Axis1x_Soap>java -cp "C:/Yash/WebServices/axis-1_4/lib/*" org.apache.axis.utils.Admin 
   server src/com/github/yash777/deploy.wsdd
<?xml version="1.0" encoding="UTF-8"?>
<Admin>Done processing</Admin>
```

---

#### RPC/encoded <sup>Followed [digizol link...](https://www.digizol.com/2008/07/web-service-axis-tutorial-client-server.html)</sup>

```
server-config.wsdd - default generated with following elements
<service name="HelloWorld" provider="java:RPC">
  <parameter name="className" value="com.github.yash777.HelloWorldSoapBindingImpl"/>
```

```
org.apache.axis.InternalException: org.apache.axis.ConfigurationException: org.xml.sax.SAXException: 
Fatal Error: URI=null Line=42: The content of elements must consist of well-formed character data or markup.

server-config.wsdd: Line=42
<<parameter name="className" value="com.github.yash777.HelloWorldSoapBindingImpl"/>
https://stackoverflow.com/a/59197738/5081877
```

Here we need to use generated server implementation classes, other wise we will the following error.

```
AXIS error
Sorry, something seems to have gone wrong... here are the details:

Fault - ; nested exception is: 
	org.apache.axis.ConfigurationException: Could not find class for the service named: com.github.yash777.HelloWorldSoapBindingImpl
Hint: you may need to copy your class files/tree into the right location (which depends on the servlet system you are using).; nested exception is: 
	java.lang.ClassNotFoundException: com.github.yash777.HelloWorldSoapBindingImpl
AxisFault
 faultCode: {http://schemas.xmlsoap.org/soap/envelope/}Server.generalException
 faultSubcode: 
 faultString: Could not find class for the service named: com.github.yash777.HelloWorldSoapBindingImpl
Hint: you may need to copy your class files/tree into the right location (which depends on the servlet system you are using).; nested exception is: 
	java.lang.ClassNotFoundException: com.github.yash777.HelloWorldSoapBindingImpl
 faultActor: 
 faultNode: 
 faultDetail: 
	{http://xml.apache.org/axis/}hostname:neondevappsr001

Could not find class for the service named: com.github.yash777.HelloWorldSoapBindingImpl
Hint: you may need to copy your class files/tree into the right location (which depends on the servlet system you are using).; nested exception is: 
	java.lang.ClassNotFoundException: com.github.yash777.HelloWorldSoapBindingImpl
	at org.apache.axis.providers.java.JavaProvider.getServiceClass(JavaProvider.java:432)
	at org.apache.axis.providers.java.JavaProvider.initServiceDesc(JavaProvider.java:461)
	at org.apache.axis.handlers.soap.SOAPService.getInitializedServiceDesc(SOAPService.java:286)
```

---

#### Document/literal wrapped <sup>Server `apache-tomcat-8.0.32`</sup>

If you dont want to use Server implementation classes change the file `server-config.wsdd` to `style="wrapped" use="literal", className=com.github.yash777.HelloWorld`

```
Axis1x_Soap
 - WebContent
    - WEB_INT - server-config.wsdd [Generated WSDD file]
    - wsdl - HelloWorld.wsdl [Generated WSDL File]

server-config.wsdd - [Change the following]
<!-- <service name="HelloWorld" provider="java:RPC"> -->
<service name="HelloWorld" provider="java:RPC" style="wrapped" use="literal">
 
<!-- <parameter name="className" value="com.github.yash777.HelloWorldSoapBindingImpl"/>  -->
<parameter name="className" value="com.github.yash777.HelloWorld"/>


Any Way we are not using this: just for info File: deploy.wsdd

<!-- Services from HelloWorldService WSDL service -->
<!-- <service name="HelloWorld" provider="java:RPC" style="rpc" use="encoded"> -->
<service name="HelloWorld" provider="java:RPC" style="wrapped" use="literal">
  <parameter name="className" value="com.github.yash777.HelloWorld"/>
  <!-- <parameter name="className" value="com.github.yash777.HelloWorldSoapBindingImpl"/> -->
```



