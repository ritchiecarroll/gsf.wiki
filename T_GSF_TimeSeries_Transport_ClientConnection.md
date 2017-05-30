# ClientConnection Class
 

Represents a <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a> client connection to the <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.Transport.ClientConnection<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ClientConnection : <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class ClientConnection
	Implements <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class ClientConnection : <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type ClientConnection =  
    class
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.ClientConnection = function();

Type.createClass(
	'GSF.TimeSeries.Transport.ClientConnection',
	null,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The ClientConnection type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_ClientConnection__ctor">ClientConnection</a></td><td>
Creates a new ClientConnection instance.</td></tr></table>&nbsp;
<a href="#clientconnection-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_Authenticated">Authenticated</a></td><td>
Gets or sets authenticated state of this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_CipherIndex">CipherIndex</a></td><td>
Gets current cipher index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_ClientID">ClientID</a></td><td>
Gets client ID of this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_ClientNotFoundExceptionOccurred">ClientNotFoundExceptionOccurred</a></td><td>
Gets or sets flag that indicates if the socket exception for "No client found for ID [Guid]" has been thrown.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_CommandChannel">CommandChannel</a></td><td>
Gets <a href="T_GSF_Communication_IServer">IServer</a> command channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_ConnectionID">ConnectionID</a></td><td>
Gets the connection identification of this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_DataChannel">DataChannel</a></td><td>
Gets or sets reference to <a href="T_GSF_Communication_UdpServer">UdpServer</a> data channel, attaching to or detaching from events as needed, associated with this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_Encoding">Encoding</a></td><td>
Character encoding used to send messages to subscriber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_IPAddress">IPAddress</a></td><td>
Gets the IP address of the remote client connection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_IsConnected">IsConnected</a></td><td>
Gets connected state of the associated client socket.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_IsSubscribed">IsSubscribed</a></td><td>
Gets or sets IsSubscribed state.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_KeyIVs">KeyIVs</a></td><td>
Gets active and standby keys and initialization vectors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_LastCipherKeyUpdateTime">LastCipherKeyUpdateTime</a></td><td>
Gets time of last cipher key update.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_Name">Name</a></td><td>
Gets the subscriber name of this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_OperationalModes">OperationalModes</a></td><td>
Gets or sets a set of flags that define ways in which the subscriber and publisher communicate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_PublishChannel">PublishChannel</a></td><td>
Gets <a href="T_GSF_Communication_IServer">IServer</a> publication channel - that is, data channel if defined otherwise command channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_SharedSecret">SharedSecret</a></td><td>
Gets or sets shared secret used to lookup cipher keys only known to client and server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_Status">Status</a></td><td>
Gets a formatted message describing the status of this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_SubscriberAcronym">SubscriberAcronym</a></td><td>
Gets or sets the subscriber acronym of this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_SubscriberID">SubscriberID</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> based subscriber ID of this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_SubscriberInfo">SubscriberInfo</a></td><td>
Gets or sets subscriber info for this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_SubscriberName">SubscriberName</a></td><td>
Gets or sets the subscriber name of this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_Subscription">Subscription</a></td><td>
Gets or sets subscription associated with this ClientConnection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_ValidIPAddresses">ValidIPAddresses</a></td><td>
Gets or sets the list of valid IP addresses that this client can connect from.</td></tr></table>&nbsp;
<a href="#clientconnection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_ClientConnection_Dispose">Dispose()</a></td><td>
Releases all the resources used by the ClientConnection object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_ClientConnection_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ClientConnection object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_ClientConnection_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the ClientConnection object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_ClientConnection_GetCommandChannelSocket">GetCommandChannelSocket</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> instance used by this client connection to send and receive data over the command channel.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_ClientConnection_RotateCipherKeys">RotateCipherKeys</a></td><td>
Rotates or initializes the crypto keys for this ClientConnection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#clientconnection-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#clientconnection-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />