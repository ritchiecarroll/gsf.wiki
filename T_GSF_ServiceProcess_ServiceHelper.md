# ServiceHelper Class
 

Component that provides added functionality to a Windows Service.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ServiceProcess.ServiceHelper<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ServiceHelper))]
public class ServiceHelper : <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, 
	<a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(GetType(ServiceHelper))>
Public Class ServiceHelper
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
	Implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ServiceHelper))]
public ref class ServiceHelper : public <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, 
	<a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ServiceHelper))>]
type ServiceHelper =  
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
GSF.ServiceProcess.ServiceHelper = function();

Type.createClass(
	'GSF.ServiceProcess.ServiceHelper',
	<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>,
	<a href="T_GSF_Configuration_IPersistSettings">GSF.Configuration.IPersistSettings</a>);
```

The ServiceHelper type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper__ctor">ServiceHelper()</a></td><td>
Initializes a new instance of the ServiceHelper class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper__ctor_1">ServiceHelper(IContainer)</a></td><td>
Initializes a new instance of the ServiceHelper class.</td></tr></table>&nbsp;
<a href="#servicehelper-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_ClientRequestHandlers">ClientRequestHandlers</a></td><td>
Gets a list of <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a> registered for handling requests from <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_ClientRequestHistory">ClientRequestHistory</a></td><td>
Gets a list of <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> for requests made by <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the ServiceHelper is currently enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_ErrorLogger">ErrorLogger</a></td><td>
Gets the <a href="P_GSF_ServiceProcess_ServiceHelper_ErrorLogger">ErrorLogger</a> component used for logging errors encountered in the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_HealthMonitorInterval">HealthMonitorInterval</a></td><td>
Gets or sets the interval, in seconds, over which to sample the performance monitor for health statistics.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_LogStatusUpdates">LogStatusUpdates</a></td><td>
Gets or sets a boolean value that indicates whether messages sent using <a href="M_GSF_ServiceProcess_ServiceHelper_UpdateStatus_1">UpdateStatus(UpdateType, String, Object[])</a> or <a href="M_GSF_ServiceProcess_ServiceHelper_UpdateStatus_3">UpdateStatus(Guid, UpdateType, String, Object[])</a> are to be logged to the <a href="P_GSF_ServiceProcess_ServiceHelper_StatusLog">StatusLog</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_MaxStatusUpdatesFrequency">MaxStatusUpdatesFrequency</a></td><td>
Gets or sets the maximum number of status update messages that can be issued in a second without getting suppressed from being displayed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_MaxStatusUpdatesLength">MaxStatusUpdatesLength</a></td><td>
Gets or sets the maximum numbers of characters allowed in update status messages without getting suppressed from being displayed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_MonitorServiceHealth">MonitorServiceHealth</a></td><td>
Gets or sets a boolean value that indicates whether the health of the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a> is to be monitored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_Name">Name</a></td><td>
Gets the unique identifier of the ServiceHelper.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a> to which the ServiceHelper will provided added functionality.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_PerformanceMonitor">PerformanceMonitor</a></td><td>
Gets the <a href="P_GSF_ServiceProcess_ServiceHelper_PerformanceMonitor">PerformanceMonitor</a> object used for monitoring the health of the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the settings of ServiceHelper are to be saved to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_Processes">Processes</a></td><td>
Gets a list of <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> defined in the ServiceHelper.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_ProcessScheduler">ProcessScheduler</a></td><td>
Gets the <a href="T_GSF_Scheduling_ScheduleManager">ScheduleManager</a> component used for scheduling defined <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a></td><td>
Gets a list of <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> for remote clients connected to the <a href="P_GSF_ServiceProcess_ServiceHelper_RemotingServer">RemotingServer</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_RemotingServer">RemotingServer</a></td><td>
Gets or sets the <a href="T_GSF_Communication_ServerBase">ServerBase</a> component used for communicating with <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_RequestHistoryLimit">RequestHistoryLimit</a></td><td>
Gets or sets the maximum number of <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> entries to be maintained in the <a href="P_GSF_ServiceProcess_ServiceHelper_ClientRequestHistory">ClientRequestHistory</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_SecureRemoteInteractions">SecureRemoteInteractions</a></td><td>
Gets or sets a boolean value that indicates whether ServiceHelper will secure remote interactions from <a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_SerializationFormat">SerializationFormat</a></td><td>
Gets or sets a value that indicates the desired message <a href="T_GSF_SerializationFormat">SerializationFormat</a> for interaction with <a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_ServiceComponents">ServiceComponents</a></td><td>
Gets a list of components that implement the <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a> interface used by the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the settings of ServiceHelper are to be saved to the config file if the <a href="P_GSF_ServiceProcess_ServiceHelper_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_Status">Status</a></td><td>
Gets the descriptive status of the ServiceHelper.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_StatusLog">StatusLog</a></td><td>
Gets the <a href="T_GSF_IO_LogFile">LogFile</a> component used for logging status messages to a text file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_SupportFileManagementCommands">SupportFileManagementCommands</a></td><td>
Gets or sets boolean value that indicates whether the ServiceHelper will have support for file-management commands.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_SupportSystemCommands">SupportSystemCommands</a></td><td>
Gets or sets a boolean value that indicates whether ServiceHelper commands will have support for system-level access (-system switch).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceHelper_SupportTelnetSessions">SupportTelnetSessions</a></td><td>
Gets or sets a boolean value that indicates whether the ServiceHelper will have support for remote telnet-like sessions.</td></tr></table>&nbsp;
<a href="#servicehelper-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_AddProcess">AddProcess(Action(String, Object[]), String)</a></td><td>
Adds a new <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> to the ServiceHelper.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_AddProcess_1">AddProcess(Action(String, Object[]), String, Object[])</a></td><td>
Adds a new <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> to the ServiceHelper.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_AddScheduledProcess_1">AddScheduledProcess(Action(String, Object[]), String, String)</a></td><td>
Adds a new <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> to the ServiceHelper that executes on a schedule.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_AddScheduledProcess">AddScheduledProcess(Action(String, Object[]), String, Object[], String)</a></td><td>
Adds a new <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> to the ServiceHelper that executes on a schedule.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_BeginInit">BeginInit</a></td><td>
Performs necessary operations before the ServiceHelper properties are initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_DisconnectClient">DisconnectClient</a></td><td>
Disconnects the client from the service.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ServiceHelper object and optionally releases the managed resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/d9yzd5cx" target="_blank">Component.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_EndInit">EndInit</a></td><td>
Performs necessary operations after the ServiceHelper properties are initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/az5741fh" target="_blank">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_FindClientRequestHandler">FindClientRequestHandler</a></td><td>
Returns the <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a> object for the specified *handlerCommand*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_FindConnectedClient">FindConnectedClient</a></td><td>
Returns the <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> object for the specified *clientID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_FindProcess">FindProcess</a></td><td>
Returns the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> for the specified *processName*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6szz9afc" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> or by its <a href="http://msdn2.microsoft.com/en-us/library/bxa2xz9d" target="_blank">Container</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_Initialize">Initialize</a></td><td>
Initializes the ServiceHelper.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_LoadSettings">LoadSettings()</a></td><td>
Loads saved settings of the ServiceHelper from the config file if the <a href="P_GSF_ServiceProcess_ServiceHelper_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_LoadSettings_1">LoadSettings(Boolean)</a></td><td>
Loads saved settings of the ServiceHelper from the config file if the <a href="P_GSF_ServiceProcess_ServiceHelper_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_LogException">LogException</a></td><td>
Log exception to <a href="P_GSF_ServiceProcess_ServiceHelper_ErrorLogger">ErrorLogger</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnLoggedException">OnLoggedException</a></td><td>
Raises <a href="E_GSF_ServiceProcess_ServiceHelper_LoggedException">LoggedException</a> event with logged exception.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnPause">OnPause</a></td><td>
To be called from the <a href="http://msdn2.microsoft.com/en-us/library/57c21sbf" target="_blank">OnPause()</a> method of <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnProcessStateChanged">OnProcessStateChanged</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ProcessStateChanged">ProcessStateChanged</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnReceivedClientRequest">OnReceivedClientRequest</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ReceivedClientRequest">ReceivedClientRequest</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnResume">OnResume</a></td><td>
To be called from the <a href="http://msdn2.microsoft.com/en-us/library/1tex5547" target="_blank">OnContinue()</a> method of <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnServicePaused">OnServicePaused</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ServicePaused">ServicePaused</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnServicePausing">OnServicePausing</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ServicePausing">ServicePausing</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnServiceResumed">OnServiceResumed</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ServiceResumed">ServiceResumed</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnServiceResuming">OnServiceResuming</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ServiceResuming">ServiceResuming</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnServiceStarted">OnServiceStarted</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ServiceStarted">ServiceStarted</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnServiceStarting">OnServiceStarting</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ServiceStarting">ServiceStarting</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnServiceStopped">OnServiceStopped</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ServiceStopped">ServiceStopped</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnServiceStopping">OnServiceStopping</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ServiceStopping">ServiceStopping</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnShutdown">OnShutdown</a></td><td>
To be called from the <a href="http://msdn2.microsoft.com/en-us/library/za79d99t" target="_blank">OnShutdown()</a> method of <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnStart">OnStart</a></td><td>
To be called from the <a href="http://msdn2.microsoft.com/en-us/library/39hw3bdf" target="_blank">OnStart(String[])</a> method of <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnStop">OnStop</a></td><td>
To be called from the <a href="http://msdn2.microsoft.com/en-us/library/zb556kzw" target="_blank">OnStop()</a> method of <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnSystemShutdown">OnSystemShutdown</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_SystemShutdown">SystemShutdown</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_OnUpdatedStatus">OnUpdatedStatus</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_UpdatedStatus">UpdatedStatus</a> event with the updated status message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_RemoveProcess">RemoveProcess</a></td><td>
Removes an existing <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> from the ServiceHelper.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_RemoveScheduledProcess">RemoveScheduledProcess</a></td><td>
Removes an existing <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> from the ServiceHelper that is scheduled for automatic execution.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_SaveSettings">SaveSettings()</a></td><td>
Saves settings of the ServiceHelper to the config file if the <a href="P_GSF_ServiceProcess_ServiceHelper_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_SaveSettings_1">SaveSettings(Boolean)</a></td><td>
Saves settings of the ServiceHelper to the config file if the <a href="P_GSF_ServiceProcess_ServiceHelper_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_ScheduleProcess">ScheduleProcess(String, String)</a></td><td>
Schedules an existing <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> for automatic execution.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_ScheduleProcess_1">ScheduleProcess(String, String, Boolean)</a></td><td>
Schedules an existing <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> for automatic execution.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_SendActionableResponse">SendActionableResponse</a></td><td>
Sends an actionable response to client along with an optional formatted message and attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_SendResponse">SendResponse(ServiceResponse)</a></td><td>
Sends the specified *response* to all <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_SendResponse_1">SendResponse(Guid, ServiceResponse)</a></td><td>
Sends the specified *response* to the specified *client* only.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_SendResponse_2">SendResponse(Guid, ServiceResponse, Boolean)</a></td><td>
Sends the specified *response* to the specified *client* only.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_UnscheduleProcess">UnscheduleProcess</a></td><td>
Unschedules an existing <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> scheduled for automatic execution.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_UpdateStatus_1">UpdateStatus(UpdateType, String, Object[])</a></td><td>
Provides a status update to all <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_UpdateStatus_3">UpdateStatus(Guid, UpdateType, String, Object[])</a></td><td>
Provides a status update to the specified *client*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_UpdateStatus">UpdateStatus(UpdateType, Boolean, String, Object[])</a></td><td>
Provides a status update to all <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_UpdateStatus_2">UpdateStatus(Guid, UpdateType, Boolean, String, Object[])</a></td><td>
Provides a status update to the specified *client*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_UpdateStatusAppendLine">UpdateStatusAppendLine(UpdateType, String, Object[])</a></td><td>
Provides a line terminated status update to all <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceHelper_UpdateStatusAppendLine_1">UpdateStatusAppendLine(Guid, UpdateType, String, Object[])</a></td><td>
Provides a line terminated status update to the specified *client*.</td></tr></table>&nbsp;
<a href="#servicehelper-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_LoggedException">LoggedException</a></td><td>
Provides notification of when there is an exception logged.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_ProcessStateChanged">ProcessStateChanged</a></td><td>
Occurs when the state of a defined <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> changes.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_ReceivedClientRequest">ReceivedClientRequest</a></td><td>
Occurs when a request is received from one of the <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_ServicePaused">ServicePaused</a></td><td>
Occurs when the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a> has paused.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_ServicePausing">ServicePausing</a></td><td>
Occurs when the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a> is pausing.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_ServiceResumed">ServiceResumed</a></td><td>
Occurs when the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a> has resumed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_ServiceResuming">ServiceResuming</a></td><td>
Occurs when the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a> is resuming.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_ServiceStarted">ServiceStarted</a></td><td>
Occurs when the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a> has started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_ServiceStarting">ServiceStarting</a></td><td>
Occurs when the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a> is starting.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_ServiceStopped">ServiceStopped</a></td><td>
Occurs when the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a> has stopped.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_ServiceStopping">ServiceStopping</a></td><td>
Occurs when the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a> is stopping.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_SystemShutdown">SystemShutdown</a></td><td>
Occurs when the system is being shutdown.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceHelper_UpdatedStatus">UpdatedStatus</a></td><td>
Provides notification of when status messages were sent to consumer(s).</td></tr></table>&nbsp;
<a href="#servicehelper-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultHealthMonitorInterval">DefaultHealthMonitorInterval</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_HealthMonitorInterval">HealthMonitorInterval</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultLogStatusUpdates">DefaultLogStatusUpdates</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_LogStatusUpdates">LogStatusUpdates</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultMaxStatusUpdatesFrequency">DefaultMaxStatusUpdatesFrequency</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_MaxStatusUpdatesFrequency">MaxStatusUpdatesFrequency</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultMaxStatusUpdatesLength">DefaultMaxStatusUpdatesLength</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_MaxStatusUpdatesLength">MaxStatusUpdatesLength</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultMonitorServiceHealth">DefaultMonitorServiceHealth</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_MonitorServiceHealth">MonitorServiceHealth</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultPersistSettings">DefaultPersistSettings</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_PersistSettings">PersistSettings</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultRequestHistoryLimit">DefaultRequestHistoryLimit</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_RequestHistoryLimit">RequestHistoryLimit</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultSecureRemoteInteractions">DefaultSecureRemoteInteractions</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_SecureRemoteInteractions">SecureRemoteInteractions</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultSerializationFormat">DefaultSerializationFormat</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_SerializationFormat">SerializationFormat</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultSettingsCategory">DefaultSettingsCategory</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_SettingsCategory">SettingsCategory</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultSupportFileManagementCommands">DefaultSupportFileManagementCommands</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_SupportFileManagementCommands">SupportFileManagementCommands</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultSupportSystemCommands">DefaultSupportSystemCommands</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_SupportSystemCommands">SupportSystemCommands</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceProcess_ServiceHelper_DefaultSupportTelnetSessions">DefaultSupportTelnetSessions</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceProcess_ServiceHelper_SupportTelnetSessions">SupportTelnetSessions</a> property.</td></tr></table>&nbsp;
<a href="#servicehelper-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#servicehelper-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br /><a href="T_GSF_ServiceProcess_ServiceProcess">GSF.ServiceProcess.ServiceProcess</a><br /><a href="T_GSF_ServiceProcess_ServiceResponse">GSF.ServiceProcess.ServiceResponse</a><br /><a href="T_GSF_ServiceProcess_ClientInfo">GSF.ServiceProcess.ClientInfo</a><br /><a href="T_GSF_ServiceProcess_ClientRequest">GSF.ServiceProcess.ClientRequest</a><br /><a href="T_GSF_ServiceProcess_ClientRequestHandler">GSF.ServiceProcess.ClientRequestHandler</a><br />