# ServerBase Class
 

Base class for a server involved in server-client communication.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Communication.ServerBase<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Communication_TcpServer">GSF.Communication.TcpServer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Communication_TlsServer">GSF.Communication.TlsServer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Communication_UdpServer">GSF.Communication.UdpServer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Communication_ZeroMQServer">GSF.Communication.ZeroMQServer</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ServerBase))]
public abstract class ServerBase : <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, 
	<a href="T_GSF_Communication_IServer">IServer</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, 
	<a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(GetType(ServerBase))>
Public MustInherit Class ServerBase
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
	Implements <a href="T_GSF_Communication_IServer">IServer</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ServerBase))]
public ref class ServerBase abstract : public <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, 
	<a href="T_GSF_Communication_IServer">IServer</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, 
	<a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ServerBase))>]
type ServerBase =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
        interface <a href="T_GSF_Communication_IServer">IServer</a>
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.ServerBase = function();

Type.createClass(
	'GSF.Communication.ServerBase',
	<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>,
	<a href="T_GSF_Communication_IServer">GSF.Communication.IServer</a>,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>,
	<a href="T_GSF_Configuration_IPersistSettings">GSF.Configuration.IPersistSettings</a>);
```

The ServerBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase__ctor">ServerBase()</a></td><td>
Initializes a new instance of the server.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase__ctor_1">ServerBase(TransportProtocol, String)</a></td><td>
Initializes a new instance of the server.</td></tr></table>&nbsp;
<a href="#serverbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ClientIDs">ClientIDs</a></td><td>
Gets the IDs of clients connected to the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ConfigurationString">ConfigurationString</a></td><td>
Gets or sets the data required by the server to initialize.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_CurrentState">CurrentState</a></td><td>
Gets the current <a href="T_GSF_Communication_ServerState">ServerState</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the server is currently enabled.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Communication_ServerBase_Initialized">Initialized</a></td><td>
Gets a boolean value that indicates whether the server has been initialized.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_MaxClientConnections">MaxClientConnections</a></td><td>
Gets or sets the maximum number of clients that can connect to the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_Name">Name</a></td><td>
Gets the unique identifier of the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the server settings are to be saved to the config file.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Communication_ServerBase_ReadIndicies">ReadIndicies</a></td><td>
Gets current read indices for received data buffers incremented at each <a href="M_GSF_Communication_ServerBase_Read">Read(Guid, Byte[], Int32, Int32)</a> call.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ReceiveBufferSize">ReceiveBufferSize</a></td><td>
Gets or sets the size of the buffer used by the server for receiving data from the clients.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_RunTime">RunTime</a></td><td>
Gets the <a href="T_GSF_Units_Time">Time</a> for which the server has been running.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_SendBufferSize">SendBufferSize</a></td><td>
Gets or sets the size of the buffer used by the server for sending data to the clients.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ServerID">ServerID</a></td><td>
Gets the server's ID.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the server settings are to be saved to the config file if the <a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_Status">Status</a></td><td>
Gets the descriptive status of the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_TextEncoding">TextEncoding</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> to be used for the text sent to the connected clients.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_TransportProtocol">TransportProtocol</a></td><td>
Gets the <a href="P_GSF_Communication_ServerBase_TransportProtocol">TransportProtocol</a> used by the server for the transportation of data with the clients.</td></tr></table>&nbsp;
<a href="#serverbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_BeginInit">BeginInit</a></td><td>
Performs necessary operations before the server properties are initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_ServerBase_Create">Create</a></td><td>
Create a communications server</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_DisconnectAll">DisconnectAll</a></td><td>
Disconnects all of the connected clients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_DisconnectOne">DisconnectOne</a></td><td>
When overridden in a derived class, disconnects a connected client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the server and optionally releases the managed resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/d9yzd5cx" target="_blank">Component.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_EndInit">EndInit</a></td><td>
Performs necessary operations after the server properties are initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
Initializes the server.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_IsClientConnected">IsClientConnected</a></td><td>
Determines whether the given client is currently connected to the server.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_LoadSettings">LoadSettings</a></td><td>
Loads saved server settings from the config file if the <a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Multicast">Multicast(Byte[])</a></td><td>
Sends data to all of the connected clients synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Multicast_2">Multicast(Object)</a></td><td>
Sends data to all of the connected clients synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Multicast_3">Multicast(String)</a></td><td>
Sends data to all of the connected clients synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Multicast_1">Multicast(Byte[], Int32, Int32)</a></td><td>
Sends data to all of the connected clients synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_MulticastAsync">MulticastAsync(Byte[])</a></td><td>
Sends data to all of the connected clients asynchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_MulticastAsync_2">MulticastAsync(Object)</a></td><td>
Sends data to all of the connected clients asynchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_MulticastAsync_3">MulticastAsync(String)</a></td><td>
Sends data to all of the connected clients asynchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_MulticastAsync_1">MulticastAsync(Byte[], Int32, Int32)</a></td><td>
Sends data to all of the connected clients asynchronously.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnClientConnected">OnClientConnected</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ClientConnected">ClientConnected</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnClientConnectingException">OnClientConnectingException</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ClientConnectingException">ClientConnectingException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnClientDisconnected">OnClientDisconnected</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ClientDisconnected">ClientDisconnected</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnReceiveClientData">OnReceiveClientData</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ReceiveClientData">ReceiveClientData</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnReceiveClientDataComplete">OnReceiveClientDataComplete</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ReceiveClientDataComplete">ReceiveClientDataComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnReceiveClientDataException">OnReceiveClientDataException</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ReceiveClientDataException">ReceiveClientDataException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnSendClientDataComplete">OnSendClientDataComplete</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_SendClientDataComplete">SendClientDataComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnSendClientDataException">OnSendClientDataException</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_SendClientDataException">SendClientDataException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnSendClientDataStart">OnSendClientDataStart</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_SendClientDataStart">SendClientDataStart</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnServerStarted">OnServerStarted</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ServerStarted">ServerStarted</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnServerStopped">OnServerStopped</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_ServerStopped">ServerStopped</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_OnUnhandledUserException">OnUnhandledUserException</a></td><td>
Raises the <a href="E_GSF_Communication_ServerBase_UnhandledUserException">UnhandledUserException</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Read">Read</a></td><td>
When overridden in a derived class, reads a number of bytes from the current received data buffer and writes those bytes into a byte array at the specified offset.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_ReStart">ReStart</a></td><td>
Re-starts the server if currently running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SaveSettings">SaveSettings</a></td><td>
Saves server settings to the config file if the <a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_SendDataToAsync">SendDataToAsync</a></td><td>
When overridden in a derived class, sends data to the specified client asynchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendTo">SendTo(Guid, Byte[])</a></td><td>
Sends data to the specified client synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendTo_2">SendTo(Guid, Object)</a></td><td>
Sends data to the specified client synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendTo_3">SendTo(Guid, String)</a></td><td>
Sends data to the specified client synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendTo_1">SendTo(Guid, Byte[], Int32, Int32)</a></td><td>
Sends data to the specified client synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendToAsync">SendToAsync(Guid, Byte[])</a></td><td>
Sends data to the specified client asynchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendToAsync_2">SendToAsync(Guid, Object)</a></td><td>
Sends data to the specified client asynchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendToAsync_3">SendToAsync(Guid, String)</a></td><td>
Sends data to the specified client asynchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_SendToAsync_1">SendToAsync(Guid, Byte[], Int32, Int32)</a></td><td>
Sends data to the specified client asynchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Start">Start</a></td><td>
When overridden in a derived class, starts the server.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ServerBase_Stop">Stop</a></td><td>
When overridden in a derived class, stops the server.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ServerBase_ValidateConfigurationString">ValidateConfigurationString</a></td><td>
When overridden in a derived class, validates the specified *configurationString*.</td></tr></table>&nbsp;
<a href="#serverbase-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ClientConnected">ClientConnected</a></td><td>
Occurs when a client connects to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ClientConnectingException">ClientConnectingException</a></td><td>
Occurs when an exception is encountered while a client is connecting.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ClientDisconnected">ClientDisconnected</a></td><td>
Occurs when a client disconnects from the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ReceiveClientData">ReceiveClientData</a></td><td>
Occurs when unprocessed data has been received from a client.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ReceiveClientDataComplete">ReceiveClientDataComplete</a></td><td>
Occurs when data received from a client has been processed and is ready for consumption.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ReceiveClientDataException">ReceiveClientDataException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when receiving data from a client.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_SendClientDataComplete">SendClientDataComplete</a></td><td>
Occurs when data has been sent to a client.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_SendClientDataException">SendClientDataException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when sending data to a client.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_SendClientDataStart">SendClientDataStart</a></td><td>
Occurs when data is being sent to a client.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ServerStarted">ServerStarted</a></td><td>
Occurs when the server is started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_ServerStopped">ServerStopped</a></td><td>
Occurs when the server is stopped.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ServerBase_UnhandledUserException">UnhandledUserException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered in a user-defined function via an event dispatch.</td></tr></table>&nbsp;
<a href="#serverbase-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_ServerBase_DefaultMaxClientConnections">DefaultMaxClientConnections</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_ServerBase_MaxClientConnections">MaxClientConnections</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_ServerBase_DefaultPersistSettings">DefaultPersistSettings</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_ServerBase_DefaultReceiveBufferSize">DefaultReceiveBufferSize</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_ServerBase_ReceiveBufferSize">ReceiveBufferSize</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_ServerBase_DefaultSendBufferSize">DefaultSendBufferSize</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_ServerBase_SendBufferSize">SendBufferSize</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_ServerBase_DefaultSettingsCategory">DefaultSettingsCategory</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_ServerBase_SettingsCategory">SettingsCategory</a> property.</td></tr></table>&nbsp;
<a href="#serverbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#serverbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Communication">GSF.Communication Namespace</a><br />