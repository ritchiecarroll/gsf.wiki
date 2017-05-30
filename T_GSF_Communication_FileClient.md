# FileClient Class
 

Represents a communication client based on <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Communication_ClientBase">GSF.Communication.ClientBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Communication.FileClient<br />
**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class FileClient : <a href="T_GSF_Communication_ClientBase">ClientBase</a>
```

**VB**<br />
``` VB
Public Class FileClient
	Inherits <a href="T_GSF_Communication_ClientBase">ClientBase</a>
```

**C++**<br />
``` C++
public ref class FileClient : public <a href="T_GSF_Communication_ClientBase">ClientBase</a>
```

**F#**<br />
``` F#
type FileClient =  
    class
        inherit <a href="T_GSF_Communication_ClientBase">ClientBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.FileClient = function();

Type.createClass(
	'GSF.Communication.FileClient',
	<a href="T_GSF_Communication_ClientBase">GSF.Communication.ClientBase</a>);
```

The FileClient type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_FileClient__ctor">FileClient()</a></td><td>
Initializes a new instance of the FileClient class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_FileClient__ctor_1">FileClient(IContainer)</a></td><td>
Initializes a new instance of the FileClient class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_FileClient__ctor_2">FileClient(String)</a></td><td>
Initializes a new instance of the FileClient class.</td></tr></table>&nbsp;
<a href="#fileclient-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_FileClient_AutoRepeat">AutoRepeat</a></td><td>
Gets or sets a boolean value that indicates whether receiving (reading) of data is to be repeated endlessly.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_FileClient_Client">Client</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> object for the FileClient.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_ConnectionString">ConnectionString</a></td><td>
Gets or sets the data required by the client to connect to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_ConnectionTime">ConnectionTime</a></td><td>
Gets the <a href="T_GSF_Units_Time">Time</a> for which the client has been connected to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_CurrentState">CurrentState</a></td><td>
Gets the current <a href="T_GSF_Communication_ClientState">ClientState</a>.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the client is currently enabled.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_FileClient_FileAccessMode">FileAccessMode</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> value to be used when opening the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_FileClient_FileOpenMode">FileOpenMode</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> value to be used when opening the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_FileClient_FileShareMode">FileShareMode</a></td><td>
Gets or set the <a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a> value to be used when opening the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_MaxConnectionAttempts">MaxConnectionAttempts</a></td><td>
Gets or sets the maximum number of times the client will attempt to connect to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_Name">Name</a></td><td>
Gets the unique identifier of the client.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the client settings are to be saved to the config file.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Communication_ClientBase_ReadIndex">ReadIndex</a></td><td>
Gets or sets current read index for received data buffer incremented at each <a href="M_GSF_Communication_ClientBase_Read">Read(Byte[], Int32, Int32)</a> call.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_ReceiveBufferSize">ReceiveBufferSize</a></td><td>
Gets or sets the size of the buffer used by the client for receiving data from the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_FileClient_ReceiveInterval">ReceiveInterval</a></td><td>
Gets or sets the number of milliseconds to pause before receiving (reading) the next available set of data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_FileClient_ReceiveOnDemand">ReceiveOnDemand</a></td><td>
Gets or sets a boolean value that indicates whether receiving (reading) of data will be initiated manually by calling <a href="M_GSF_Communication_FileClient_ReadNextBuffer">ReadNextBuffer()</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_SendBufferSize">SendBufferSize</a></td><td>
Gets or sets the size of the buffer used by the client for sending data to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_FileClient_ServerUri">ServerUri</a></td><td>
Gets the server URI of the FileClient.
 (Overrides <a href="P_GSF_Communication_ClientBase_ServerUri">ClientBase.ServerUri</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the client settings are to be saved to the config file if the <a href="P_GSF_Communication_ClientBase_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_FileClient_StartingOffset">StartingOffset</a></td><td>
Gets or sets the starting point relative to the beginning of the file from where the data is to be received (read).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_Statistics">Statistics</a></td><td>
Gets the <a href="T_GSF_Communication_TransportStatistics">TransportStatistics</a> for the client connection.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_Status">Status</a></td><td>
Gets the descriptive status of the client.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_TextEncoding">TextEncoding</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> to be used for the text sent to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Communication_ClientBase_TrackStatistics">TrackStatistics</a></td><td>
Determines whether the base class should track statistics.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_TransportProtocol">TransportProtocol</a></td><td>
Gets the <a href="P_GSF_Communication_ClientBase_TransportProtocol">TransportProtocol</a> used by the client for the transportation of data with the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr></table>&nbsp;
<a href="#fileclient-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_BeginInit">BeginInit</a></td><td>
Performs necessary operations before the client properties are initialized.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_Connect">Connect</a></td><td>
Connects the client to the server synchronously.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_FileClient_ConnectAsync">ConnectAsync</a></td><td>
Connects the FileClient to the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> asynchronously.
 (Overrides <a href="M_GSF_Communication_ClientBase_ConnectAsync">ClientBase.ConnectAsync()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_FileClient_Disconnect">Disconnect</a></td><td>
Disconnects the FileClient from the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>.
 (Overrides <a href="M_GSF_Communication_ClientBase_Disconnect">ClientBase.Disconnect()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_FileClient_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the FileClient and optionally releases the managed resources.
 (Overrides <a href="M_GSF_Communication_ClientBase_Dispose">ClientBase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_EndInit">EndInit</a></td><td>
Performs necessary operations after the client properties are initialized.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_Initialize">Initialize</a></td><td>
Initializes the client.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_FileClient_LoadSettings">LoadSettings</a></td><td>
Loads saved FileClient settings from the config file if the <a href="P_GSF_Communication_ClientBase_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Communication_ClientBase_LoadSettings">ClientBase.LoadSettings()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_OnConnectionAttempt">OnConnectionAttempt</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_ConnectionAttempt">ConnectionAttempt</a> event.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_OnConnectionEstablished">OnConnectionEstablished</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_ConnectionEstablished">ConnectionEstablished</a> event.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_FileClient_OnConnectionException">OnConnectionException</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_ConnectionException">ConnectionException</a> event.
 (Overrides <a href="M_GSF_Communication_ClientBase_OnConnectionException">ClientBase.OnConnectionException(Exception)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_OnConnectionTerminated">OnConnectionTerminated</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_ConnectionTerminated">ConnectionTerminated</a> event.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_OnReceiveData">OnReceiveData</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_ReceiveData">ReceiveData</a> event.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_OnReceiveDataComplete">OnReceiveDataComplete</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_ReceiveDataComplete">ReceiveDataComplete</a> event.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_OnReceiveDataException">OnReceiveDataException</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_ReceiveDataException">ReceiveDataException</a> event.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_OnSendDataComplete">OnSendDataComplete</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_SendDataComplete">SendDataComplete</a> event.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_OnSendDataException">OnSendDataException</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_SendDataException">SendDataException</a> event.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_OnSendDataStart">OnSendDataStart</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_SendDataStart">SendDataStart</a> event.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_OnUnhandledUserException">OnUnhandledUserException</a></td><td>
Raises the <a href="E_GSF_Communication_ClientBase_UnhandledUserException">UnhandledUserException</a> event.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_FileClient_Read">Read</a></td><td>
Reads a number of bytes from the current received data buffer and writes those bytes into a byte array at the specified offset.
 (Overrides <a href="M_GSF_Communication_ClientBase_Read">ClientBase.Read(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_FileClient_ReadNextBuffer">ReadNextBuffer</a></td><td>
Reads next data buffer from the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_FileClient_SaveSettings">SaveSettings</a></td><td>
Saves FileClient settings to the config file if the <a href="P_GSF_Communication_ClientBase_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Communication_ClientBase_SaveSettings">ClientBase.SaveSettings()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_Send">Send(Byte[])</a></td><td>
Sends data to the server synchronously.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_Send_2">Send(Object)</a></td><td>
Sends data to the server synchronously.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_Send_3">Send(String)</a></td><td>
Sends data to the server synchronously.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_Send_1">Send(Byte[], Int32, Int32)</a></td><td>
Sends data to the server synchronously.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_SendAsync">SendAsync(Byte[])</a></td><td>
Sends data to the server asynchronously.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_SendAsync_2">SendAsync(Object)</a></td><td>
Sends data to the server asynchronously.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_SendAsync_3">SendAsync(String)</a></td><td>
Sends data to the server asynchronously.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Communication_ClientBase_SendAsync_1">SendAsync(Byte[], Int32, Int32)</a></td><td>
Sends data to the server asynchronously.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_FileClient_SendDataAsync">SendDataAsync</a></td><td>
Sends (writes) data to the file asynchronously.
 (Overrides <a href="M_GSF_Communication_ClientBase_SendDataAsync">ClientBase.SendDataAsync(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_UpdateBytesReceived">UpdateBytesReceived</a></td><td>
Updates the <a href="P_GSF_Communication_ClientBase_Statistics">Statistics</a> pertaining to bytes received.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_ClientBase_UpdateBytesSent">UpdateBytesSent</a></td><td>
Updates the <a href="P_GSF_Communication_ClientBase_Statistics">Statistics</a> pertaining to bytes sent.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Communication_FileClient_ValidateConnectionString">ValidateConnectionString</a></td><td>
Validates the specified *connectionString*.
 (Overrides <a href="M_GSF_Communication_ClientBase_ValidateConnectionString">ClientBase.ValidateConnectionString(String)</a>.)</td></tr></table>&nbsp;
<a href="#fileclient-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_ConnectionAttempt">ConnectionAttempt</a></td><td>
Occurs when client is attempting connection to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_ConnectionEstablished">ConnectionEstablished</a></td><td>
Occurs when client connection to the server is established.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_ConnectionException">ConnectionException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered during connection attempt to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_ConnectionTerminated">ConnectionTerminated</a></td><td>
Occurs when client connection to the server is terminated.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_ReceiveData">ReceiveData</a></td><td>
Occurs when unprocessed data has been received from the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_ReceiveDataComplete">ReceiveDataComplete</a></td><td>
Occurs when data received from the server has been processed and is ready for consumption.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_ReceiveDataException">ReceiveDataException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when receiving data from the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_SendDataComplete">SendDataComplete</a></td><td>
Occurs when the client has successfully sent data to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_SendDataException">SendDataException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when sending data to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_SendDataStart">SendDataStart</a></td><td>
Occurs when the client begins sending data to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_ClientBase_UnhandledUserException">UnhandledUserException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered in a user-defined function via an event dispatch.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr></table>&nbsp;
<a href="#fileclient-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_FileClient_DefaultAutoRepeat">DefaultAutoRepeat</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_FileClient_AutoRepeat">AutoRepeat</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_FileClient_DefaultConnectionString">DefaultConnectionString</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_ClientBase_ConnectionString">ConnectionString</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_FileClient_DefaultFileAccessMode">DefaultFileAccessMode</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_FileClient_FileAccessMode">FileAccessMode</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_FileClient_DefaultFileOpenMode">DefaultFileOpenMode</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_FileClient_FileOpenMode">FileOpenMode</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_FileClient_DefaultFileShareMode">DefaultFileShareMode</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_FileClient_FileShareMode">FileShareMode</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_FileClient_DefaultReceiveInterval">DefaultReceiveInterval</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_FileClient_ReceiveInterval">ReceiveInterval</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_FileClient_DefaultReceiveOnDemand">DefaultReceiveOnDemand</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_FileClient_ReceiveOnDemand">ReceiveOnDemand</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_FileClient_DefaultStartingOffset">DefaultStartingOffset</a></td><td>
Specifies the default value for the <a href="P_GSF_Communication_FileClient_StartingOffset">StartingOffset</a> property.</td></tr></table>&nbsp;
<a href="#fileclient-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#fileclient-class">Back to Top</a>

## Examples
This example shows how to use FileClient for writing data to a file: 
```
using System;
using GSF.Communication;

class Program
{
    static FileClient s_client;

    static void Main(string[] args)
    {
        // Initialize the client.
        s_client = new FileClient(@"File=c:\File.txt");
        s_client.Initialize();
        // Register event handlers.
        s_client.ConnectionAttempt += s_client_ConnectionAttempt;
        s_client.ConnectionEstablished += s_client_ConnectionEstablished;
        s_client.ConnectionTerminated += s_client_ConnectionTerminated;
        s_client.SendDataComplete += s_client_SendDataComplete;
        // Connect the client.
        s_client.Connect();

        // Write user input to the file.
        string input;
        while (string.Compare(input = Console.ReadLine(), "Exit", true) != 0)
        {
            s_client.Send(input + "\r\n");
        }

        // Disconnect the client on shutdown.
        s_client.Dispose();
    }

    static void s_client_ConnectionAttempt(object sender, EventArgs e)
    {
        Console.WriteLine("Client is connecting to file.");
    }

    static void s_client_ConnectionEstablished(object sender, EventArgs e)
    {
        Console.WriteLine("Client connected to file.");
    }

    static void s_client_ConnectionTerminated(object sender, EventArgs e)
    {
        Console.WriteLine("Client disconnected from file.");
    }

    static void s_client_SendDataComplete(object sender, EventArgs e)
    {
        Console.WriteLine(string.Format("Sent data - {0}", s_client.TextEncoding.GetString(s_client.Client.SendBuffer)));
    }
}
```
 This example shows how to use FileClient for reading data to a file: 
```
using System;
using GSF;
using GSF.Communication;

class Program
{
    static FileClient s_client;

    static void Main(string[] args)
    {
        // Initialize the client.
        s_client = new FileClient(@"File=c:\File.txt");
        s_client.Initialize();
        // Register event handlers.
        s_client.ConnectionAttempt += s_client_ConnectionAttempt;
        s_client.ConnectionEstablished += s_client_ConnectionEstablished;
        s_client.ConnectionTerminated += s_client_ConnectionTerminated;
        s_client.ReceiveDataComplete += s_client_ReceiveDataComplete;
        // Connect the client.
        s_client.Connect();

        // Wait for client to read data.
        Console.ReadLine();

        // Disconnect the client on shutdown.
        s_client.Dispose();
    }

    static void s_client_ConnectionAttempt(object sender, EventArgs e)
    {
        Console.WriteLine("Client is connecting to file.");
    }

    static void s_client_ConnectionEstablished(object sender, EventArgs e)
    {
        Console.WriteLine("Client connected to file.");
    }

    static void s_client_ConnectionTerminated(object sender, EventArgs e)
    {
        Console.WriteLine("Client disconnected from file.");
    }

    static void s_client_ReceiveDataComplete(object sender, EventArgs<byte[], int> e)
    {
        Console.WriteLine(string.Format("Received data - {0}", s_client.TextEncoding.GetString(e.Argument1, 0, e.Argument2)));
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Communication">GSF.Communication Namespace</a><br />