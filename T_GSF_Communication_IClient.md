# IClient Interface
 

Defines a client involved in server-client communication.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IClient : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**VB**<br />
``` VB
Public Interface IClient
	Inherits <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**C++**<br />
``` C++
public interface class IClient : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**F#**<br />
``` F#
type IClient =  
    interface
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.IClient = function();
GSF.Communication.IClient.createInterface('GSF.Communication.IClient');
```

The IClient type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_IClient_ConnectionString">ConnectionString</a></td><td>
Gets or sets the data required by the client to connect to the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_IClient_ConnectionTime">ConnectionTime</a></td><td>
Gets the <a href="T_GSF_Units_Time">Time</a> for which the client has been connected to the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_IClient_CurrentState">CurrentState</a></td><td>
Gets the current <a href="T_GSF_Communication_ClientState">ClientState</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the object is enabled.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_IClient_MaxConnectionAttempts">MaxConnectionAttempts</a></td><td>
Gets or sets the maximum number of times the client will attempt to connect to the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Name">Name</a></td><td>
Gets the name of the object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_IClient_ReceiveBufferSize">ReceiveBufferSize</a></td><td>
Gets or sets the size of the buffer used by the client for receiving data from the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_IClient_SendBufferSize">SendBufferSize</a></td><td>
Gets or sets the size of the buffer used by the client for receiving data from the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_IClient_ServerUri">ServerUri</a></td><td>
Gets the server URI.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_IClient_Statistics">Statistics</a></td><td>
Gets the <a href="T_GSF_Communication_TransportStatistics">TransportStatistics</a> for the client connection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_IClient_TextEncoding">TextEncoding</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> to be used for the text sent to the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_IClient_TransportProtocol">TransportProtocol</a></td><td>
Gets the <a href="P_GSF_Communication_IClient_TransportProtocol">TransportProtocol</a> used by the client for the transportation of data with the server.</td></tr></table>&nbsp;
<a href="#iclient-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_IClient_Connect">Connect</a></td><td>
Connects client to the server synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_IClient_ConnectAsync">ConnectAsync</a></td><td>
Connects client to the server asynchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_IClient_Disconnect">Disconnect</a></td><td>
Disconnects client from the server synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ISupportLifecycle_Initialize">Initialize</a></td><td>
Initializes the state of the object.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_IClient_Read">Read</a></td><td>
Reads a number of bytes from the current received data buffer and writes those bytes into a byte array at the specified offset.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_IClient_Send">Send</a></td><td>
Sends data to the server synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_IClient_SendAsync">SendAsync</a></td><td>
Sends data to the server asynchronously.</td></tr></table>&nbsp;
<a href="#iclient-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ConnectionAttempt">ConnectionAttempt</a></td><td>
Occurs when client is attempting connection to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ConnectionEstablished">ConnectionEstablished</a></td><td>
Occurs when client connection to the server is established.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ConnectionException">ConnectionException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered during connection attempt to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ConnectionTerminated">ConnectionTerminated</a></td><td>
Occurs when client connection to the server is terminated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a></td><td>
Raised after the source object has been properly disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ReceiveData">ReceiveData</a></td><td>
Occurs when unprocessed data has been received from the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ReceiveDataComplete">ReceiveDataComplete</a></td><td>
Occurs when data received from the server has been processed and is ready for consumption.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ReceiveDataException">ReceiveDataException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when receiving data from the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_SendDataComplete">SendDataComplete</a></td><td>
Occurs when the client has successfully sent data to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_SendDataException">SendDataException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when sending data to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_SendDataStart">SendDataStart</a></td><td>
Occurs when the client begins sending data to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_UnhandledUserException">UnhandledUserException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered in a user-defined function via an event dispatch.</td></tr></table>&nbsp;
<a href="#iclient-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Communication">GSF.Communication Namespace</a><br />