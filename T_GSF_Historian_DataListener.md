# DataListener Class
 

Represents a listener that can receive time-series data in real-time using <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>s.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Historian.DataListener<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(DataListener))]
public class DataListener : <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, 
	<a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(GetType(DataListener))>
Public Class DataListener
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
	Implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(DataListener))]
public ref class DataListener : public <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, 
	<a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(DataListener))>]
type DataListener =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataListener = function();

Type.createClass(
	'GSF.Historian.DataListener',
	<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>,
	<a href="T_GSF_Configuration_IPersistSettings">GSF.Configuration.IPersistSettings</a>);
```

The DataListener type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener__ctor">DataListener()</a></td><td>
Initializes a new instance of the DataListener class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener__ctor_1">DataListener(IContainer)</a></td><td>
Initializes a new instance of the DataListener class.</td></tr></table>&nbsp;
<a href="#datalistener-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_CacheData">CacheData</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="P_GSF_Historian_DataListener_Data">Data</a> is to be updated with the latest time-series data.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_ConnectToServer">ConnectToServer</a></td><td>
Gets or sets a boolean value that indicates whether the DataListener will connect to the <a href="P_GSF_Historian_DataListener_Server">Server</a> for receiving the time-series data or the <a href="P_GSF_Historian_DataListener_Server">Server</a> will make a connection to the DataListener on the specified <a href="P_GSF_Historian_DataListener_Port">Port</a> for sending time-series data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_Data">Data</a></td><td>
Gets the newest time-series data received by the DataListener.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the DataListener is currently enabled.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_ID">ID</a></td><td>
Gets or sets the alpha-numeric identifier of the DataListener.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_InitializeData">InitializeData</a></td><td>
Gets or sets a boolean value that indicates whether the DataListener will initialize the <a href="P_GSF_Historian_DataListener_Data">Data</a> from the <a href="P_GSF_Historian_DataListener_Server">Server</a> on startup.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_InitializeDataTimeout">InitializeDataTimeout</a></td><td>
Gets or sets the time (in milliseconds) to wait for the <a href="P_GSF_Historian_DataListener_Data">Data</a> to be initialized from the <a href="P_GSF_Historian_DataListener_Server">Server</a> on <a href="M_GSF_Historian_DataListener_Start">Start()</a>up.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_Name">Name</a></td><td>
Gets the unique identifier of the DataListener.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_Parser">Parser</a></td><td>
Gets the underlying <a href="T_GSF_Historian_Packets_PacketParser">PacketParser</a> used the DataListener for extracting the time-series data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the settings of DataListener are to be saved to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_Port">Port</a></td><td>
Gets or sets the network port of the <a href="P_GSF_Historian_DataListener_Server">Server</a> where the DataListener will connect to get the time-series data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_Protocol">Protocol</a></td><td>
Gets or sets the <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> to be used for receiving time-series data from the <a href="P_GSF_Historian_DataListener_Server">Server</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_RunTime">RunTime</a></td><td>
Gets the up-time (in seconds) of the DataListener.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_Server">Server</a></td><td>
Gets or sets the DNS name or IP address of the server from where the DataListener will get the time-series data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the settings of DataListener are to be saved to the config file if the <a href="P_GSF_Historian_DataListener_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_Status">Status</a></td><td>
Gets the descriptive status of the DataListener.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_TotalBytesReceived">TotalBytesReceived</a></td><td>
Gets the total number of bytes received by the DataListener since it was <a href="M_GSF_Historian_DataListener_Start">Start()</a>ed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataListener_TotalPacketsReceived">TotalPacketsReceived</a></td><td>
Gets the total number of packets received by the DataListener since it was <a href="M_GSF_Historian_DataListener_Start">Start()</a>ed.</td></tr></table>&nbsp;
<a href="#datalistener-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_BeginInit">BeginInit</a></td><td>
Performs necessary operations before the DataListener properties are initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the DataListener and optionally releases the managed resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/d9yzd5cx" target="_blank">Component.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_EndInit">EndInit</a></td><td>
Performs necessary operations after the DataListener properties are initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_Equals">Equals</a></td><td>
Determines whether the current DataListener object is equal to *obj*.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/az5741fh" target="_blank">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_FindData">FindData</a></td><td>
Gets the current data for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for the current DataListener object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6szz9afc" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> or by its <a href="http://msdn2.microsoft.com/en-us/library/bxa2xz9d" target="_blank">Container</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_Initialize">Initialize</a></td><td>
Initializes the DataListener.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_LoadSettings">LoadSettings</a></td><td>
Loads saved settings for the DataListener from the config file if the <a href="P_GSF_Historian_DataListener_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnDataChanged">OnDataChanged</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_DataChanged">DataChanged</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnDataExtracted">OnDataExtracted</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_DataExtracted">DataExtracted</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnDataInitComplete">OnDataInitComplete</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_DataInitComplete">DataInitComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnDataInitFailure">OnDataInitFailure</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_DataInitFailure">DataInitFailure</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnDataInitPartial">OnDataInitPartial</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_DataInitPartial">DataInitPartial</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnDataInitStart">OnDataInitStart</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_DataInitStart">DataInitStart</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnListenerStarted">OnListenerStarted</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_ListenerStarted">ListenerStarted</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnListenerStarting">OnListenerStarting</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_ListenerStarting">ListenerStarting</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnListenerStopped">OnListenerStopped</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_ListenerStopped">ListenerStopped</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnListenerStopping">OnListenerStopping</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_ListenerStopping">ListenerStopping</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnSocketConnected">OnSocketConnected</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_SocketConnected">SocketConnected</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnSocketConnecting">OnSocketConnecting</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_SocketConnecting">SocketConnecting</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataListener_OnSocketDisconnected">OnSocketDisconnected</a></td><td>
Raises the <a href="E_GSF_Historian_DataListener_SocketDisconnected">SocketDisconnected</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_SaveSettings">SaveSettings</a></td><td>
Saves settings for the DataListener to the config file if the <a href="P_GSF_Historian_DataListener_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_Start">Start</a></td><td>
Starts the DataListener synchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_StartAsync">StartAsync</a></td><td>
Starts the DataListener asynchronously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataListener_Stop">Stop</a></td><td>
Stops the DataListener.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr></table>&nbsp;
<a href="#datalistener-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataChanged">DataChanged</a></td><td>
Occurs when the <a href="P_GSF_Historian_DataListener_Data">Data</a> has changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataExtracted">DataExtracted</a></td><td>
Occurs when time-series data is extracted from the received packets.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataInitComplete">DataInitComplete</a></td><td>
Occurs when the <a href="P_GSF_Historian_DataListener_Data">Data</a> is populated completely on <a href="M_GSF_Historian_DataListener_Start">Start()</a>up.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataInitFailure">DataInitFailure</a></td><td>
Occurs when the <a href="P_GSF_Historian_DataListener_Data">Data</a> cannot be populated on <a href="M_GSF_Historian_DataListener_Start">Start()</a>up due to the unavailability of the <a href="P_GSF_Historian_DataListener_Server">Server</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataInitPartial">DataInitPartial</a></td><td>
Occurs when the <a href="P_GSF_Historian_DataListener_Data">Data</a> cannot be populated completely on <a href="M_GSF_Historian_DataListener_Start">Start()</a>up.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataInitStart">DataInitStart</a></td><td>
Occurs when the <a href="P_GSF_Historian_DataListener_Data">Data</a> is being populated on <a href="M_GSF_Historian_DataListener_Start">Start()</a>up.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_ListenerStarted">ListenerStarted</a></td><td>
Occurs when the DataListener has started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_ListenerStarting">ListenerStarting</a></td><td>
Occurs when the DataListener is starting up.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_ListenerStopped">ListenerStopped</a></td><td>
Occurs when DataListener has stopped.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_ListenerStopping">ListenerStopping</a></td><td>
Occurs when the DataListener is being stopped.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_SocketConnected">SocketConnected</a></td><td>
Occurs when the underlying <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> connection for receiving time-series data is established.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_SocketConnecting">SocketConnecting</a></td><td>
Occurs when the underlying <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> connection for receiving time-series data is being attempted.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_SocketDisconnected">SocketDisconnected</a></td><td>
Occurs when the underlying <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> connection for receiving time-series data is terminated.</td></tr></table>&nbsp;
<a href="#datalistener-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_DataListener_DefaultCacheData">DefaultCacheData</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_DataListener_CacheData">CacheData</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_DataListener_DefaultConnectToServer">DefaultConnectToServer</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_DataListener_ConnectToServer">ConnectToServer</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_DataListener_DefaultID">DefaultID</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_DataListener_ID">ID</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_DataListener_DefaultInitializeData">DefaultInitializeData</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_DataListener_InitializeData">InitializeData</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_DataListener_DefaultInitializeDataTimeout">DefaultInitializeDataTimeout</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_DataListener_InitializeDataTimeout">InitializeDataTimeout</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_DataListener_DefaultPersistSettings">DefaultPersistSettings</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_DataListener_PersistSettings">PersistSettings</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_DataListener_DefaultPort">DefaultPort</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_DataListener_Port">Port</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_DataListener_DefaultProtocol">DefaultProtocol</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_DataListener_Protocol">Protocol</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_DataListener_DefaultServer">DefaultServer</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_DataListener_Server">Server</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_DataListener_DefaultSettingsCategory">DefaultSettingsCategory</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_DataListener_SettingsCategory">SettingsCategory</a> property.</td></tr></table>&nbsp;
<a href="#datalistener-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#datalistener-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian">GSF.Historian Namespace</a><br /><a href="T_GSF_Historian_IDataPoint">GSF.Historian.IDataPoint</a><br /><a href="T_GSF_Historian_Packets_PacketParser">GSF.Historian.Packets.PacketParser</a><br />