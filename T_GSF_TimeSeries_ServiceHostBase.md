# ServiceHostBase Class
 

Represents the time-series framework service host.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">System.ServiceProcess.ServiceBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.TimeSeries.ServiceHostBase<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ServiceHostBase : <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>
```

**VB**<br />
``` VB
Public Class ServiceHostBase
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>
```

**C++**<br />
``` C++
public ref class ServiceHostBase : public <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>
```

**F#**<br />
``` F#
type ServiceHostBase =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.ServiceHostBase = function();

Type.createClass(
	'GSF.TimeSeries.ServiceHostBase',
	<a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>);
```

The ServiceHostBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase__ctor">ServiceHostBase()</a></td><td>
Creates a new ServiceHostBase.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase__ctor_1">ServiceHostBase(IContainer)</a></td><td>
Creates a new ServiceHostBase from specified parameters.</td></tr></table>&nbsp;
<a href="#servicehostbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_ActionAdapters">ActionAdapters</a></td><td>
Gets reference to the <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_AllAdapters">AllAdapters</a></td><td>
Gets reference to the <a href="T_GSF_TimeSeries_Adapters_AllAdaptersCollection">AllAdaptersCollection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bw2wez51" target="_blank">AutoLog</a></td><td>
Indicates whether to report Start, Stop, Pause, and Continue commands in the event log.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/s5x0xwft" target="_blank">CanHandlePowerEvent</a></td><td>
Gets or sets a value indicating whether the service can handle notifications of computer power status changes.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w92b21z4" target="_blank">CanHandleSessionChangeEvent</a></td><td>
Gets or sets a value that indicates whether the service can handle session change events received from a Terminal Server session.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wx464xh4" target="_blank">CanPauseAndContinue</a></td><td>
Gets or sets a value indicating whether the service can be paused and resumed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7y82fxsy" target="_blank">CanShutdown</a></td><td>
Gets or sets a value indicating whether the service should be notified when the system is shutting down.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1s3bex34" target="_blank">CanStop</a></td><td>
Gets or sets a value indicating whether the service can be stopped once it has started.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_ConfigurationType">ConfigurationType</a></td><td>
Gets the defined system <a href="T_GSF_TimeSeries_ConfigurationType">ConfigurationType</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_ConsoleApplicationName">ConsoleApplicationName</a></td><td>
Gets the related remote console application name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_DataSource">DataSource</a></td><td>
Gets the currently loaded system configuration <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9dybyf4e" target="_blank">EventLog</a></td><td>
Gets an event log you can use to write notification of service command calls, such as Start and Stop, to the Application event log.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xxxfw7xf" target="_blank">ExitCode</a></td><td>
Gets or sets the exit code for the service.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_InputAdapters">InputAdapters</a></td><td>
Gets reference to the <a href="T_GSF_TimeSeries_Adapters_InputAdapterCollection">InputAdapterCollection</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_NodeID">NodeID</a></td><td>
Gets the current node ID.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_NodeIDQueryString">NodeIDQueryString</a></td><td>
Gets the current node ID formatted for use in a SQL query string based on <a href="P_GSF_TimeSeries_ServiceHostBase_ConfigurationType">ConfigurationType</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_OutputAdapters">OutputAdapters</a></td><td>
Gets reference to the <a href="T_GSF_TimeSeries_Adapters_OutputAdapterCollection">OutputAdapterCollection</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_RemotingServer">RemotingServer</a></td><td>
Gets reference to the <a href="T_GSF_Communication_TcpServer">TcpServer</a> based remoting server.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms149220" target="_blank">ServiceHandle</a></td><td>
Gets the service control handle for the service.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ServiceHostBase_ServiceHelper">ServiceHelper</a></td><td>
Gets access to the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z8sxfb5y" target="_blank">ServiceName</a></td><td>
Gets or sets the short name used to identify the service to the system.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr></table>&nbsp;
<a href="#servicehostbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_ActionRequestHandler">ActionRequestHandler</a></td><td>
Generic adapter request handler.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_AuthenticateRequestHandler">AuthenticateRequestHandler</a></td><td>
Attempts to authenticate or re-authenticate to network shares.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_CacheCurrentConfiguration">CacheCurrentConfiguration</a></td><td>
Caches the current system configuration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_DisplayResponseMessage">DisplayResponseMessage</a></td><td>
Displays a response message to client requester.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_DisplayStatusMessage">DisplayStatusMessage(String, UpdateType)</a></td><td>
Displays a broadcast message to all subscribed clients.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_DisplayStatusMessage_1">DisplayStatusMessage(String, UpdateType, Boolean)</a></td><td>
Displays a broadcast message to all subscribed clients.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_DisplayStatusMessage_3">DisplayStatusMessage(String, UpdateType, Object[])</a></td><td>
Displays a broadcast message to all subscribed clients.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_DisplayStatusMessage_2">DisplayStatusMessage(String, UpdateType, Boolean, Object[])</a></td><td>
Displays a broadcast message to all subscribed clients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ServiceHostBase object and optionally releases the managed resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/0edwyfx9" target="_blank">ServiceBase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/az5741fh" target="_blank">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_GetRequestedAdapter">GetRequestedAdapter(ClientRequestInfo)</a></td><td>
Gets requested <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_GetRequestedAdapter_1">GetRequestedAdapter(ClientRequestInfo, IAdapterCollection)</a></td><td>
Gets requested <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> and its containing <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_GetRequestedCollection">GetRequestedCollection</a></td><td>
Gets requested <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6szz9afc" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> or by its <a href="http://msdn2.microsoft.com/en-us/library/bxa2xz9d" target="_blank">Container</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_HealthMonitorProcessHandler">HealthMonitorProcessHandler</a></td><td>
Event handler for scheduled health monitor display.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_InitializeRequestHandler">InitializeRequestHandler</a></td><td>
Performs initialization or reinitialization of specified adapter or collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_InitializeServiceHelper">InitializeServiceHelper</a></td><td>
Initializes the service helper.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_InvokeRequestHandler">InvokeRequestHandler</a></td><td>
Invokes specified adapter command.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_ListCommandsRequestHandler">ListCommandsRequestHandler</a></td><td>
Lists possible commands of specified adapter.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_ListRequestHandler">ListRequestHandler</a></td><td>
Displays status of specified adapter or collection.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_LogEventRequestHandler">LogEventRequestHandler</a></td><td>
Sends remote entry for logging.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_LogException">LogException</a></td><td>
Logs an exception to the service helper <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_LogExceptionHandler">LogExceptionHandler</a></td><td>
Event handler for processing exceptions encountered while writing entries to a log file.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_OnContinue">OnContinue</a></td><td>
Handles service continue event.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/1tex5547" target="_blank">ServiceBase.OnContinue()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4yw1h2c8" target="_blank">OnCustomCommand</a></td><td>
When implemented in a derived class, <a href="http://msdn2.microsoft.com/en-us/library/4yw1h2c8" target="_blank">OnCustomCommand(Int32)</a> executes when the Service Control Manager (SCM) passes a custom command to the service. Specifies actions to take when a command with the specified parameter value occurs.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_OnPause">OnPause</a></td><td>
Handles service pause event.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/57c21sbf" target="_blank">ServiceBase.OnPause()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/33w4s8x1" target="_blank">OnPowerEvent</a></td><td>
When implemented in a derived class, executes when the computer's power status has changed. This applies to laptop computers when they go into suspended mode, which is not the same as a system shutdown.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms149215" target="_blank">OnSessionChange</a></td><td>
Executes when a change event is received from a Terminal Server session.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_OnShutdown">OnShutdown</a></td><td>
Handles service shut down event.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/za79d99t" target="_blank">ServiceBase.OnShutdown()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_OnStart">OnStart</a></td><td>
Handles service start event.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/39hw3bdf" target="_blank">ServiceBase.OnStart(String[])</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_OnStop">OnStop</a></td><td>
Handles service stop event.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zb556kzw" target="_blank">ServiceBase.OnStop()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_RefreshRoutesRequestHandler">RefreshRoutesRequestHandler</a></td><td>
Recalculates routing tables.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_ReloadConfigRequestHandler">ReloadConfigRequestHandler</a></td><td>
Manually reloads system configuration.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_ReportingProcessHandler">ReportingProcessHandler</a></td><td>
Event handler for scheduled reporting services.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms149216" target="_blank">RequestAdditionalTime</a></td><td>
Requests additional time for a pending operation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_RestartServiceHandler">RestartServiceHandler</a></td><td>
Attempts to restart the hose service.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_SendResponse">SendResponse(ClientRequestInfo, Boolean)</a></td><td>
Sends an actionable response to client.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_SendResponse_1">SendResponse(ClientRequestInfo, Boolean, String, Object[])</a></td><td>
Sends an actionable response to client with a formatted message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_SendResponseWithAttachment">SendResponseWithAttachment</a></td><td>
Sends an actionable response to client with a formatted message and attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d6yz0bxd" target="_blank">ServiceMainCallback</a></td><td>
Registers the command handler and starts the service.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_ServiceStartedHandler">ServiceStartedHandler</a></td><td>
Event handler for service started operation.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_ServiceStartingHandler">ServiceStartingHandler</a></td><td>
Event handler for service starting operations.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_ServiceStoppingHandler">ServiceStoppingHandler</a></td><td>
Event handler for service stopping operation.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_StartRequestHandler">StartRequestHandler</a></td><td>
Starts specified adapter.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_StatusExportProcessHandler">StatusExportProcessHandler</a></td><td>
Event handler for scheduled adapter status export.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms149218" target="_blank">Stop</a></td><td>
Stops the executing service.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/5xh5cfw0" target="_blank">ServiceBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_StopRequestHandler">StopRequestHandler</a></td><td>
Stops specified adapter.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_TemporalSupportRequestHandler">TemporalSupportRequestHandler</a></td><td>
Determines support for temporal processing from existing adapters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ServiceHostBase_UpdateConfigFileRequestHandler">UpdateConfigFileRequestHandler</a></td><td>
Updates an option in the configuration file.</td></tr></table>&nbsp;
<a href="#servicehostbase-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr></table>&nbsp;
<a href="#servicehostbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#servicehostbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />