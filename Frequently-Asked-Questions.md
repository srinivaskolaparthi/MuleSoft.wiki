Welcome to the MuleSoft wiki!

Difference between Transports and Connectors?

Ans)Transports and Connectors
A transport is a data carrier that carries messages between applications using a 
specific protocol. Mule provides support for various standard 
transports (JMS, HTTP, etc.) along with a facility to create custom transports by 
extending org.mule.transport.AbstractConnector.

A connector represents the configuration of a specific transport. For example, a 
JMS connector uses a queue or topic to receive and send data; a HTTP connector uses 
a port to exchange data. The specific queue, topic, or port is specified within the 
connector. Connectors can be specified globally (for the entire Mule application) 
or locally at the service level.