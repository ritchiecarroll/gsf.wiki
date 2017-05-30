# GSF.Communication Namespace
 

Contains high-level classes and components related to any data communications including sockets, serial and file based transports used to simplify and standardize data access.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_ClientBase">ClientBase</a></td><td>
Base class for a client involved in server-client communication.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Communication_FileClient">FileClient</a></td><td>
Represents a communication client based on <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_Payload">Payload</a></td><td>
A helper class containing methods for manipulation of payload.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Communication_SerialClient">SerialClient</a></td><td>
Represents a communication client based on <a href="http://msdn2.microsoft.com/en-us/library/30swa673" target="_blank">SerialPort</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_ServerBase">ServerBase</a></td><td>
Base class for a server involved in server-client communication.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Communication_TcpClient">TcpClient</a></td><td>
Represents a TCP-based communication client.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Communication_TcpServer">TcpServer</a></td><td>
Represents a TCP-based communication server.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_TlsClient">TlsClient</a></td><td>
Represents a TCP-based communication client with SSL authentication and encryption.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_TlsServer">TlsServer</a></td><td>
Represents a TCP-based communication server with SSL authentication and encryption.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_TlsServer_TlsSocket">TlsServer.TlsSocket</a></td><td>
Represents a socket that has been wrapped in an <a href="F_GSF_Communication_TlsServer_TlsSocket_SslStream">SslStream</a> for encryption.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_Transport">Transport</a></td><td>
Defines helper methods related to IP socket based communications.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_TransportProvider_1">TransportProvider(T)</a></td><td>
A class for managing the communication between server and client.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_TransportStatistics">TransportStatistics</a></td><td>
A class for statistics related to server-client communication.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Communication_UdpClient">UdpClient</a></td><td>
Represents a UDP-based communication server.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Communication_UdpServer">UdpServer</a></td><td>
Represents a UDP-based communication server.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_ZeroMQClient">ZeroMQClient</a></td><td>
Represents a ZeroMQ DEALER style socket as a communication client.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Communication_ZeroMQServer">ZeroMQServer</a></td><td>
Represents a ZeroMQ ROUTER style socket as a communication server.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Communication_IClient">IClient</a></td><td>
Defines a client involved in server-client communication.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Communication_IServer">IServer</a></td><td>
Defines a server involved in server-client communication.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Communication_ClientIdentificationMode">ClientIdentificationMode</a></td><td>
Defines modes by which the UDP server will identify its clients when receiving messages.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Communication_ClientState">ClientState</a></td><td>
Indicates the current state of the client.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Communication_IPStack">IPStack</a></td><td>
IP stack enumeration.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Communication_ServerState">ServerState</a></td><td>
Indicates the current state of the server.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a></td><td>
Indicates the protocol used in server-client communication.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Communication_ZeroMQTransportProtocol">ZeroMQTransportProtocol</a></td><td>
Indicates the transport protocol used in ZeroMQ communications.</td></tr></table>&nbsp;
