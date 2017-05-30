# ZeroMQServer Class
 

Represents a ZeroMQ ROUTER style socket as a communication server.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Communication_ServerBase">GSF.Communication.ServerBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Communication.ZeroMQServer<br />
**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ZeroMQServer : <a href="T_GSF_Communication_ServerBase">ServerBase</a>
```

**VB**<br />
``` VB
Public Class ZeroMQServer
	Inherits <a href="T_GSF_Communication_ServerBase">ServerBase</a>
```

**C++**<br />
``` C++
public ref class ZeroMQServer : public <a href="T_GSF_Communication_ServerBase">ServerBase</a>
```

**F#**<br />
``` F#
type ZeroMQServer =  
    class
        inherit <a href="T_GSF_Communication_ServerBase">ServerBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.ZeroMQServer = function();

Type.createClass(
	'GSF.Communication.ZeroMQServer',
	<a href="T_GSF_Communication_ServerBase">GSF.Communication.ServerBase</a>);
```

The ZeroMQServer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ZeroMQServer__ctor">ZeroMQServer()</a></td><td>
Initializes a new instance of the ZeroMQServer class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ZeroMQServer__ctor_1">ZeroMQServer(IContainer)</a></td><td>
Initializes a new instance of the ZeroMQServer class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ZeroMQServer__ctor_2">ZeroMQServer(String)</a></td><td>
Initializes a new instance of the ZeroMQServer class.</td></tr></table>&nbsp;
<a href="#zeromqserver-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ClientIDs">ClientIDs</a></td><td>
Gets the IDs of clients connected to the server.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ConfigurationString">ConfigurationString</a></td><td>
Gets or sets the data required by the server to initialize.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_CurrentState">CurrentState</a></td><td>
Gets the current <a href="T_GSF_Communication_ServerState">ServerState</a>.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the server is currently enabled.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Communication_ServerBase_Initialized">Initialized</a></td><td>
Gets a boolean value that indicates whether the server has been initialized.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_MaxClientConnections">MaxClientConnections</a></td><td>
Gets or sets the maximum number of clients that can connect to the server.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ZeroMQServer_MaxReceiveQueueSize">MaxReceiveQueueSize</a></td><td>
Gets or sets the maximum size for the receive queue before payloads are dumped from the queue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ZeroMQServer_MaxSendQueueSize">MaxSendQueueSize</a></td><td>
Gets or sets the maximum size for the send queue before payloads are dumped from the queue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_Name">Name</a></td><td>
Gets the unique identifier of the server.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the server settings are to be saved to the config file.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Communication_ServerBase_ReadIndicies">ReadIndicies</a></td><td>
Gets current read indices for received data buffers incremented at each <a href="M_GSF_Communication_ServerBase_Read">Read(Guid, Byte[], Int32, Int32)</a> call.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ReceiveBufferSize">ReceiveBufferSize</a></td><td>
Gets or sets the size of the buffer used by the server for receiving data from the clients.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_RunTime">RunTime</a></td><td>
Gets the <a href="T_GSF_Units_Time">Time</a> for which the server has been running.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_SendBufferSize">SendBufferSize</a></td><td>
Gets or sets the size of the buffer used by the server for sending data to the clients.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ZeroMQServer_Server">Server</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> object for the ZeroMQServer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ServerID">ServerID</a></td><td>
Gets the server's ID.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the server settings are to be saved to the config file if the <a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ZeroMQServer_Status">Status</a></td><td>
Gets the descriptive status of the client.
 (Overrides <a href="P_GSF_Communication_ServerBase_Status">ServerBase.Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_TextEncoding">TextEncoding</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> to be used for the text sent to the connected clients.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ZeroMQServer_TransportProtocol">TransportProtocol</a></td><td>
Gets the <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> used by the server for the transportation of data with the clients.
 (Overrides <a href="P_GSF_Communication_ServerBase_TransportProtocol">ServerBase.TransportProtocol</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ZeroMQServer_ZeroMQTransportProtocol">ZeroMQTransportProtocol</a></td><td>
Gets or sets the ZeroMQ transport protocol to use for the ZeroMQServer.</td></tr></table>&nbsp;
<a href="#zeromqserver-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_BeginInit">BeginInit</a></td><td>
Performs necessary operations before the server properties are initialized.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_DisconnectAll">DisconnectAll</a></td><td>
Disconnects all of the connected clients.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ZeroMQServer_DisconnectOne">DisconnectOne</a></td><td>
Disconnects the specified connected client.
 (Overrides <a href="M_GSF_Communication_ServerBase_DisconnectOne">ServerBase.DisconnectOne(Guid)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ZeroMQServer_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ZeroMQServer object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_Communication_ServerBase_Dispose">ServerBase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_EndInit">EndInit</a></td><td>
Performs necessary operations after the server properties are initialized.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/az5741fh" target="_blank">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6szz9afc" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> or by its <a href="http://msdn2.microsoft.com/en-us/library/bxa2xz9d" target="_blank">Container</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Initialize">Initialize</a></td><td>
Initializes the server.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_IsClientConnected">IsClientConnected</a></td><td>
Determines whether the given client is currently connected to the server.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ZeroMQServer_LoadSettings">LoadSettings</a></td><td>
Loads saved ZeroMQServer settings from the config file if the <a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Communication_ServerBase_LoadSettings">ServerBase.LoadSettings()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Multicast">Multicast(Byte[])</a></td><td>
Sends data to all of the connected clients synchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Multicast_2">Multicast(Object)</a></td><td>
Sends data to all of the connected clients synchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Multicast_3">Multicast(String)</a></td><td>
Sends data to all of the connected clients synchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Multicast_1">Multicast(Byte[], Int32, Int32)</a></td><td>
Sends data to all of the connected clients synchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_MulticastAsync">MulticastAsync(Byte[])</a></td><td>
Sends data to all of the connected clients asynchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_MulticastAsync_2">MulticastAsync(Object)</a></td><td>
Sends data to all of the connected clients asynchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_MulticastAsync_3">MulticastAsync(String)</a></td><td>
Sends data to all of the connected clients asynchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_MulticastAsync_1">MulticastAsync(Byte[], Int32, Int32)</a></td><td>
Sends data to all of the connected clients asynchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnClientConnected">OnClientConnected</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ClientConnected">ClientConnected</a> event.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ZeroMQServer_OnClientConnectingException">OnClientConnectingException</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ClientConnectingException">ClientConnectingException</a> event.
 (Overrides <a href="M_GSF_Communication_ServerBase_OnClientConnectingException">ServerBase.OnClientConnectingException(Exception)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnClientDisconnected">OnClientDisconnected</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ClientDisconnected">ClientDisconnected</a> event.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnReceiveClientData">OnReceiveClientData</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ReceiveClientData">ReceiveClientData</a> event.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnReceiveClientDataComplete">OnReceiveClientDataComplete</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ReceiveClientDataComplete">ReceiveClientDataComplete</a> event.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ZeroMQServer_OnReceiveClientDataException">OnReceiveClientDataException</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ReceiveClientDataException">ReceiveClientDataException</a> event.
 (Overrides <a href="M_GSF_Communication_ServerBase_OnReceiveClientDataException">ServerBase.OnReceiveClientDataException(Guid, Exception)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnSendClientDataComplete">OnSendClientDataComplete</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_SendClientDataComplete">SendClientDataComplete</a> event.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ZeroMQServer_OnSendClientDataException">OnSendClientDataException</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_SendClientDataException">SendClientDataException</a> event.
 (Overrides <a href="M_GSF_Communication_ServerBase_OnSendClientDataException">ServerBase.OnSendClientDataException(Guid, Exception)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnSendClientDataStart">OnSendClientDataStart</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_SendClientDataStart">SendClientDataStart</a> event.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnServerStarted">OnServerStarted</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ServerStarted">ServerStarted</a> event.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnServerStopped">OnServerStopped</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ServerStopped">ServerStopped</a> event.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ZeroMQServer_OnUnhandledUserException">OnUnhandledUserException</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_UnhandledUserException">UnhandledUserException</a> event.
 (Overrides <a href="M_GSF_Communication_ServerBase_OnUnhandledUserException">ServerBase.OnUnhandledUserException(Exception)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ZeroMQServer_Read">Read</a></td><td>
Reads a number of bytes from the current received data buffer and writes those bytes into a byte array at the specified offset.
 (Overrides <a href="M_GSF_Communication_ServerBase_Read">ServerBase.Read(Guid, Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_ReStart">ReStart</a></td><td>
Re-starts the server if currently running.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ZeroMQServer_SaveSettings">SaveSettings</a></td><td>
Saves ZeroMQServer settings to the config file if the <a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Communication_ServerBase_SaveSettings">ServerBase.SaveSettings()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ZeroMQServer_SendDataToAsync">SendDataToAsync</a></td><td>
Sends data to the specified client asynchronously.
 (Overrides <a href="M_GSF_Communication_ServerBase_SendDataToAsync">ServerBase.SendDataToAsync(Guid, Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendTo">SendTo(Guid, Byte[])</a></td><td>
Sends data to the specified client synchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendTo_2">SendTo(Guid, Object)</a></td><td>
Sends data to the specified client synchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendTo_3">SendTo(Guid, String)</a></td><td>
Sends data to the specified client synchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendTo_1">SendTo(Guid, Byte[], Int32, Int32)</a></td><td>
Sends data to the specified client synchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendToAsync">SendToAsync(Guid, Byte[])</a></td><td>
Sends data to the specified client asynchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendToAsync_2">SendToAsync(Guid, Object)</a></td><td>
Sends data to the specified client asynchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendToAsync_3">SendToAsync(Guid, String)</a></td><td>
Sends data to the specified client asynchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendToAsync_1">SendToAsync(Guid, Byte[], Int32, Int32)</a></td><td>
Sends data to the specified client asynchronously.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ZeroMQServer_Start">Start</a></td><td>
Starts the ZeroMQServer synchronously and begins accepting client connections asynchronously.
 (Overrides <a href="M_GSF_Communication_ServerBase_Start">ServerBase.Start()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ZeroMQServer_Stop">Stop</a></td><td>
Stops the ZeroMQServer synchronously and disconnects all connected clients.
 (Overrides <a href="M_GSF_Communication_ServerBase_Stop">ServerBase.Stop()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ZeroMQServer_TryGetClient">TryGetClient</a></td><td>
Gets the <a href="T_GSF_Communication_TransportProvider_1">TransportProvider(T)</a> object associated with the specified client ID.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ZeroMQServer_ValidateConfigurationString">ValidateConfigurationString</a></td><td>
Validates the specified *configurationString*.
 (Overrides <a href="M_GSF_Communication_ServerBase_ValidateConfigurationString">ServerBase.ValidateConfigurationString(String)</a>.)</td></tr></table>&nbsp;
<a href="#zeromqserver-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ClientConnected">ClientConnected</a></td><td>
Occurs when a client connects to the server.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ClientConnectingException">ClientConnectingException</a></td><td>
Occurs when an exception is encountered while a client is connecting.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ClientDisconnected">ClientDisconnected</a></td><td>
Occurs when a client disconnects from the server.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ReceiveClientData">ReceiveClientData</a></td><td>
Occurs when unprocessed data has been received from a client.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ReceiveClientDataComplete">ReceiveClientDataComplete</a></td><td>
Occurs when data received from a client has been processed and is ready for consumption.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ReceiveClientDataException">ReceiveClientDataException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when receiving data from a client.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_SendClientDataComplete">SendClientDataComplete</a></td><td>
Occurs when data has been sent to a client.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_SendClientDataException">SendClientDataException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when sending data to a client.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_SendClientDataStart">SendClientDataStart</a></td><td>
Occurs when data is being sent to a client.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ServerStarted">ServerStarted</a></td><td>
Occurs when the server is started.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ServerStopped">ServerStopped</a></td><td>
Occurs when the server is stopped.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_UnhandledUserException">UnhandledUserException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered in a user-defined function via an event dispatch.
 (Inherited from <a href="T_GSF_Communication_ServerBase">ServerBase</a>.)</td></tr></table>&nbsp;
<a href="#zeromqserver-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_ZeroMQServer_DefaultConfigurationString">DefaultConfigurationString</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_ServerBase_ConfigurationString">ConfigurationString</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_ZeroMQServer_DefaultMaxReceiveQueueSize">DefaultMaxReceiveQueueSize</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_ZeroMQServer_MaxReceiveQueueSize">MaxReceiveQueueSize</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_ZeroMQServer_DefaultMaxSendQueueSize">DefaultMaxSendQueueSize</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_ZeroMQServer_MaxSendQueueSize">MaxSendQueueSize</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_ZeroMQServer_EndpointFormatRegex">EndpointFormatRegex</a></td><td>
Regular expression used to validate the format for a ZeroMQ endpoint.</td></tr></table>&nbsp;
<a href="#zeromqserver-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#zeromqserver-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Communication">GSF.Communication Namespace</a><br />