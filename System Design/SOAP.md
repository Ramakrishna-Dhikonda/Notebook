
# Introduction

**SOAP (Simple Object Access Protocol)** is a protocol used for exchanging structured information between systems, mainly in web services. Unlike REST, which is flexible and lightweight, SOAP is strict, standardized, and XML-based. It defines a fixed way of communication where both request and response must follow a specific XML format.

At its core, SOAP works by sending messages in a structured format called a SOAP Envelope. This envelope contains two main parts: the header, which includes metadata like authentication or security, and the body, which contains the actual request or response data. Since everything is in XML, it is platform-independent but also more verbose compared to modern approaches.

```XML
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
   <Header/>
   <Body>
      <getUserRequest xmlns="http://example.com/user">
         <userId>101</userId>
      </getUserRequest>
   </Body>
</Envelope>
```

One important aspect of SOAP is that it uses something called WSDL (Web Services Description Language). This is like a contract between client and server—it clearly defines what operations are available, what request format to send, and what response to expect. Because of this strict contract, SOAP is often used in systems where reliability and clarity are critical, like banking or enterprise integrations.

SOAP also has built-in standards for things like security (WS-Security), transactions, and error handling, which makes it very powerful but also heavier and more complex to implement compared to REST.

---

**Why was SOAP used / where is it used ?**

SOAP is commonly used in enterprise-level applications where strict standards, security, and reliability are required. For example, financial systems or telecom systems often use SOAP because it supports features like message-level security and guaranteed delivery.

**What is SOAP ?**

SOAP is a protocol for exchanging data between systems using XML-based messages. It follows a strict structure with a defined contract using WSDL, which makes communication very reliable and standardized. Although it is more secure and feature-rich, it is heavier compared to REST, so nowadays REST is preferred for most web applications, while SOAP is still used in enterprise systems requiring high security and strict contracts.