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

Need to write post: https://stackoverflow.com/questions/33737782/axis-error-fault-failed-to-determine-deployed-service-names-nested-excepti

> Document/literal wrapped

```
-- Generates C:\Yash\Axis1x_Soap\HelloWorld.wsdl file
C:\Yash\Axis1x_Soap>java -cp "C:/Yash/WebServices/axis-1_4/lib/*";"C:/Yash/Axis1x_Soap/build/classes/" org.apache.axis.wsdl.Java2WSDL -o HelloWorld.wsdl -n
 urn:com.yash777.HelloWorld -l http://localhost:8080/Axis1x_Soap/services/HelloWorld com.github.yash777.HelloWorld

-- Generates C:\Yash\Axis1x_Soap\server-config.wsdd
C:\Yash\Axis1x_Soap>java -cp "C:/Yash/WebServices/axis-1_4/lib/*" org.apache.axis.utils.Admin server src/com/github/yash777/deploy.wsdd
<?xml version="1.0" encoding="UTF-8"?>
<Admin>Done processing</Admin>

Axis1x_Soap
 - WebContent
    - WEB_INT - server-config.wsdd [Generated WSDD file]
    - wsdl - HelloWorld.wsdl [Generated WSDL File]

server-config.wsdd - [Change the following]
<!-- <service name="HelloWorld" provider="java:RPC"> -->
<service name="HelloWorld" provider="java:RPC" style="wrapped" use="literal">
 
<!-- <parameter name="className" value="com.github.yash777.HelloWorldSoapBindingImpl"/>  -->
<parameter name="className" value="com.github.yash777.HelloWorld"/>


