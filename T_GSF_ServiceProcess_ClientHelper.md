# ClientHelper Class
 

Component that provides client-side functionality to <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ServiceProcess.ClientHelper<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ClientHelper))]
public class ClientHelper : <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, 
	<a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(GetType(ClientHelper))>
Public Class ClientHelper
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
	Implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ClientHelper))]
public ref class ClientHelper : public <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, 
	<a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ClientHelper))>]
type ClientHelper =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.ClientHelper = function();

Type.createClass(
	'GSF.ServiceProcess.ClientHelper',
	<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>,
	<a href="T_GSF_Configuration_IPersistSettings">GSF.Configuration.IPersistSettings</a>);
```

The ClientHelper type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper__ctor">ClientHelper()</a></td><td>
Initializes a new instance of the ClientHelper class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper__ctor_1">ClientHelper(IContainer)</a></td><td>
Initializes a new instance of the ClientHelper class.</td></tr></table>&nbsp;
<a href="#clienthelper-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ClientHelper_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the ClientHelper is currently enabled.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ClientHelper_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ClientHelper_Password">Password</a></td><td>
Gets or sets the password of the ClientHelper's user to be used for authenticating with the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ClientHelper_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the settings of ClientHelper are to be saved to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ClientHelper_RemotingClient">RemotingClient</a></td><td>
Gets or sets the <a href="T_GSF_Communication_ClientBase">ClientBase</a> object used for communicating with the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ClientHelper_SerializationFormat">SerializationFormat</a></td><td>
Gets or sets a value that indicates the desired message <a href="T_GSF_SerializationFormat">SerializationFormat</a> for interaction with <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ClientHelper_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the settings of ClientHelper are to be saved to the config file if the <a href="P_GSF_ServiceProcess_ClientHelper_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ClientHelper_StatusMessageFilter">StatusMessageFilter</a></td><td>
Gets or sets the command used to negotiate the status message filter with the service when the client connects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ClientHelper_Username">Username</a></td><td>
Gets or sets the username of the ClientHelper's user to be used for authenticating with the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr></table>&nbsp;
<a href="#clienthelper-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_BeginInit">BeginInit</a></td><td>
Performs necessary operations before the ClientHelper properties are initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_Connect">Connect</a></td><td>
Connects <a href="P_GSF_ServiceProcess_ClientHelper_RemotingClient">RemotingClient</a> to <a href="P_GSF_ServiceProcess_ServiceHelper_RemotingServer">RemotingServer</a> and wait until authentication is complete.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_Disconnect">Disconnect</a></td><td>
Disconnects <a href="P_GSF_ServiceProcess_ClientHelper_RemotingClient">RemotingClient</a> from <a href="P_GSF_ServiceProcess_ServiceHelper_RemotingServer">RemotingServer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ClientHelper object and optionally releases the managed resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/d9yzd5cx" target="_blank">Component.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_EndInit">EndInit</a></td><td>
Performs necessary operations after the ClientHelper properties are initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_Initialize">Initialize</a></td><td>
Initializes the ClientHelper.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_LoadSettings">LoadSettings</a></td><td>
Loads saved settings for the ClientHelper from the config file if the <a href="P_GSF_ServiceProcess_ClientHelper_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_OnAuthenticationFailure">OnAuthenticationFailure</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ClientHelper_AuthenticationFailure">AuthenticationFailure</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_OnAuthenticationSuccess">OnAuthenticationSuccess</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ClientHelper_AuthenticationSuccess">AuthenticationSuccess</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_OnProcessStateChanged">OnProcessStateChanged</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ClientHelper_ProcessStateChanged">ProcessStateChanged</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_OnReceivedServiceResponse">OnReceivedServiceResponse</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ClientHelper_ReceivedServiceResponse">ReceivedServiceResponse</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_OnReceivedServiceUpdate">OnReceivedServiceUpdate</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ClientHelper_ReceivedServiceUpdate">ReceivedServiceUpdate</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_OnServiceStateChanged">OnServiceStateChanged</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ClientHelper_ServiceStateChanged">ServiceStateChanged</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_OnTelnetSessionEstablished">OnTelnetSessionEstablished</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ClientHelper_TelnetSessionEstablished">TelnetSessionEstablished</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_OnTelnetSessionTerminated">OnTelnetSessionTerminated</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ClientHelper_TelnetSessionTerminated">TelnetSessionTerminated</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_PretendRequest">PretendRequest</a></td><td>
Returns an <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> object for the specified *requestCommand* that can be used to invoke <a href="P_GSF_ServiceProcess_ServiceHelper_ClientRequestHandlers">ClientRequestHandlers</a> manually as if the request was sent by a ClientHelper remotely.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_SaveSettings">SaveSettings</a></td><td>
Saves settings for the ClientHelper to the config file if the <a href="P_GSF_ServiceProcess_ClientHelper_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_SendRequest_1">SendRequest(String)</a></td><td>
Sends a request to the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a> using <a href="P_GSF_ServiceProcess_ClientHelper_RemotingClient">RemotingClient</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_SendRequest">SendRequest(ClientRequest)</a></td><td>
Sends a request to the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a> using <a href="P_GSF_ServiceProcess_ClientHelper_RemotingClient">RemotingClient</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ServiceProcess_ClientHelper_TryParseActionableResponse">TryParseActionableResponse</a></td><td>
Attempts to parse an actionable response sent from the service.</td></tr></table>&nbsp;
<a href="#clienthelper-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ClientHelper_AuthenticationFailure">AuthenticationFailure</a></td><td>
Occurs when the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a> fails to authenticate the ClientHelper.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ClientHelper_AuthenticationSuccess">AuthenticationSuccess</a></td><td>
Occurs when the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a> successfully authenticates the ClientHelper.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ClientHelper_ProcessStateChanged">ProcessStateChanged</a></td><td>
Occurs when the state of a <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> is changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ClientHelper_ReceivedServiceResponse">ReceivedServiceResponse</a></td><td>
Occurs when a custom <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> is received from the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ClientHelper_ReceivedServiceUpdate">ReceivedServiceUpdate</a></td><td>
Occurs when a status update is received from the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ClientHelper_ServiceStateChanged">ServiceStateChanged</a></td><td>
Occurs when the state of the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a> is changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ClientHelper_TelnetSessionEstablished">TelnetSessionEstablished</a></td><td>
Occurs when a telnet session has been established.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ClientHelper_TelnetSessionTerminated">TelnetSessionTerminated</a></td><td>
Occurs when a telnet session has been terminated.</td></tr></table>&nbsp;
<a href="#clienthelper-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ClientHelper_DefaultPassword">DefaultPassword</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ClientHelper_Password">Password</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ClientHelper_DefaultPersistSettings">DefaultPersistSettings</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ClientHelper_PersistSettings">PersistSettings</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ClientHelper_DefaultSettingsCategory">DefaultSettingsCategory</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ClientHelper_SettingsCategory">SettingsCategory</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ClientHelper_DefaultStatusMessageFilter">DefaultStatusMessageFilter</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ClientHelper_StatusMessageFilter">StatusMessageFilter</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ClientHelper_DefaultUsername">DefaultUsername</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ClientHelper_Username">Username</a> property.</td></tr></table>&nbsp;
<a href="#clienthelper-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#clienthelper-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />