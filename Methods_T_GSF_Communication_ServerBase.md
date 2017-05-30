# ServerBase Methods
 

The <a href="T_GSF_Communication_ServerBase">ServerBase</a> type exposes the following members.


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
<a href="#serverbase-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#serverbase-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />