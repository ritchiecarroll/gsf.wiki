# TimeSeriesDataService Class
 

Represents a REST web service for time-series data.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Adapters_Adapter">GSF.Adapters.Adapter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ServiceModel_SelfHostingService">GSF.ServiceModel.SelfHostingService</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_DataServices_DataService">GSF.Historian.DataServices.DataService</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Historian.DataServices.TimeSeriesDataService<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>(InstanceContextMode = <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a>.Single, ConcurrencyMode = <a href="http://msdn2.microsoft.com/en-us/library/ms576150" target="_blank">ConcurrencyMode</a>.Multiple)]
public class TimeSeriesDataService : <a href="T_GSF_Historian_DataServices_DataService">DataService</a>, 
	<a href="T_GSF_Historian_DataServices_ITimeSeriesDataService">ITimeSeriesDataService</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>(InstanceContextMode := <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a>.Single, ConcurrencyMode := <a href="http://msdn2.microsoft.com/en-us/library/ms576150" target="_blank">ConcurrencyMode</a>.Multiple)>
Public Class TimeSeriesDataService
	Inherits <a href="T_GSF_Historian_DataServices_DataService">DataService</a>
	Implements <a href="T_GSF_Historian_DataServices_ITimeSeriesDataService">ITimeSeriesDataService</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>(InstanceContextMode = <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a>::Single, ConcurrencyMode = <a href="http://msdn2.microsoft.com/en-us/library/ms576150" target="_blank">ConcurrencyMode</a>::Multiple)]
public ref class TimeSeriesDataService : public <a href="T_GSF_Historian_DataServices_DataService">DataService</a>, 
	<a href="T_GSF_Historian_DataServices_ITimeSeriesDataService">ITimeSeriesDataService</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>(InstanceContextMode = <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a>.Single, ConcurrencyMode = <a href="http://msdn2.microsoft.com/en-us/library/ms576150" target="_blank">ConcurrencyMode</a>.Multiple)>]
type TimeSeriesDataService =  
    class
        inherit <a href="T_GSF_Historian_DataServices_DataService">DataService</a>
        interface <a href="T_GSF_Historian_DataServices_ITimeSeriesDataService">ITimeSeriesDataService</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataServices.TimeSeriesDataService = function();

Type.createClass(
	'GSF.Historian.DataServices.TimeSeriesDataService',
	<a href="T_GSF_Historian_DataServices_DataService">GSF.Historian.DataServices.DataService</a>,
	<a href="T_GSF_Historian_DataServices_ITimeSeriesDataService">GSF.Historian.DataServices.ITimeSeriesDataService</a>);
```

The TimeSeriesDataService type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService__ctor">TimeSeriesDataService</a></td><td>
Initializes a new instance of the TimeSeriesDataService class.</td></tr></table>&nbsp;
<a href="#timeseriesdataservice-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AllowCrossDomainAccess">AllowCrossDomainAccess</a></td><td>
Gets or sets flag that indicates if web services will enable cross-domain access for Silverlight and Flash applications.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AllowedDomainList">AllowedDomainList</a></td><td>
Gets or sets comma separated list of allowed domains when <a href="P_GSF_ServiceModel_SelfHostingService_AllowCrossDomainAccess">AllowCrossDomainAccess</a> is `true`. Use * for domain wildcards, e.g., *.consoto.com.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a></td><td>
Gets or sets the <a href="T_GSF_Historian_IArchive">IArchive</a> used by the web service for its data.
 (Inherited from <a href="T_GSF_Historian_DataServices_DataService">DataService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AutomaticFormatSelectionEnabled">AutomaticFormatSelectionEnabled</a></td><td>
Gets or sets a value that determines if automatic format selection is enabled for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataServices_DataService_CloseTimeout">CloseTimeout</a></td><td>
Gets or sets the desired <a href="http://msdn2.microsoft.com/en-us/library/ms405601" target="_blank">CloseTimeout</a> used as the interval of time provided for a connection to close before the transport raises an exception.
 (Inherited from <a href="T_GSF_Historian_DataServices_DataService">DataService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_ContractInterface">ContractInterface</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> of the contract interface implemented by the web service.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_DefaultOutgoingRequestFormat">DefaultOutgoingRequestFormat</a></td><td>
Gets and sets the default outgoing request format for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_DefaultOutgoingResponseFormat">DefaultOutgoingResponseFormat</a></td><td>
Gets and sets the default outgoing response format for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Domain">Domain</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> in which the <a href="T_GSF_Adapters_Adapter">Adapter</a> is executing.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the web service is currently enabled.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_Endpoints">Endpoints</a></td><td>
Gets or sets a semicolon delimited list of URIs where the web service can be accessed.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_FaultExceptionEnabled">FaultExceptionEnabled</a></td><td>
Gets or sets the flag that specifies whether a FaultException is generated when an internal server error(HTTP status code: 500) occurs for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_HostFile">HostFile</a></td><td>
Gets or sets the path to the file where the <a href="T_GSF_Adapters_Adapter">Adapter</a> is housed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_JsonFaultHandlingEnabled">JsonFaultHandlingEnabled</a></td><td>
Gets or sets a value that determines if JSON formatted fault messages should be returned during exceptions.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_MemoryUsage">MemoryUsage</a></td><td>
Gets the memory utilization of the <a href="T_GSF_Adapters_Adapter">Adapter</a> in bytes if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>, otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Name">Name</a></td><td>
Gets the unique identifier of the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether <a href="T_GSF_Adapters_Adapter">Adapter</a> settings are to be saved to the config file.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_ProcessorUsage">ProcessorUsage</a></td><td>
Gets the % processor utilization of the <a href="T_GSF_Adapters_Adapter">Adapter</a> if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_PublishMetadata">PublishMetadata</a></td><td>
Gets or sets a boolean value that indicates whether web service metadata is to made available at all web service <a href="P_GSF_ServiceModel_SelfHostingService_Endpoints">Endpoints</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_SecurityPolicy">SecurityPolicy</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> of <a href="http://msdn2.microsoft.com/en-us/library/ms583255" target="_blank">IAuthorizationPolicy</a> to be used for securing all web service <a href="P_GSF_ServiceModel_SelfHostingService_Endpoints">Endpoints</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_ServiceEnabled">ServiceEnabled</a></td><td>
Gets or sets a boolean value that indicates whether the web service is to be enabled at startup.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/bb515827" target="_blank">WebServiceHost</a> hosting the web service.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which <a href="T_GSF_Adapters_Adapter">Adapter</a> settings are to be saved to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_Singleton">Singleton</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a> will use the current instance of the web service for processing requests or base the web service instance creation on <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a> specified in its <a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Status">Status</a></td><td>
Gets the descriptive status of the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_TypeName">TypeName</a></td><td>
Gets or sets the text representation of the <a href="T_GSF_Adapters_Adapter">Adapter</a>'s <a href="P_GSF_Adapters_Adapter_TypeName">TypeName</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_WindowsAuthentication">WindowsAuthentication</a></td><td>
Gets or sets a boolean value that indicates whether Windows Authentication is to be enabled.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr></table>&nbsp;
<a href="#timeseriesdataservice-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_Adapter_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the web service and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_Adapters_Adapter">Adapter</a> is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_GetFlashPolicy">GetFlashPolicy</a></td><td>
Gets policy stream for Flash applications.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_GetServiceAddress">GetServiceAddress</a></td><td>
Gets an address where the <a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a> will host the service.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_GetSilverlightPolicy">GetSilverlightPolicy</a></td><td>
Gets policy stream for Silverlight applications.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_GetUnusedPort">GetUnusedPort</a></td><td>
Get an unused port number.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_Initialize">Initialize</a></td><td>
Initializes the web service.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_InitializeServiceHost">InitializeServiceHost</a></td><td>
Initializes the <a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_DataService_LoadSettings">LoadSettings</a></td><td>
Loads saved web service settings from the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Historian_DataServices_DataService">DataService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnDisposed">OnDisposed</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_Disposed">Disposed</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnExecutionException">OnExecutionException</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_DataServices_DataService_OnServiceHostCreated">OnServiceHostCreated</a></td><td>
Raises the <a href="E_GSF_ServiceModel_SelfHostingService_ServiceHostCreated">ServiceHostCreated</a> event.
 (Inherited from <a href="T_GSF_Historian_DataServices_DataService">DataService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_OnServiceHostStarted">OnServiceHostStarted</a></td><td>
Raises the <a href="E_GSF_ServiceModel_SelfHostingService_ServiceHostStarted">ServiceHostStarted</a> event.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_OnServiceProcessException">OnServiceProcessException</a></td><td>
Raises the <a href="E_GSF_ServiceModel_SelfHostingService_ServiceProcessException">ServiceProcessException</a> event.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnStatusUpdate">OnStatusUpdate</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_ReadRangeCurrentTimeSeriesDataAsJson">ReadRangeCurrentTimeSeriesDataAsJson</a></td><td>
Reads current time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_ReadRangeCurrentTimeSeriesDataAsXml">ReadRangeCurrentTimeSeriesDataAsXml</a></td><td>
Reads current time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_ReadRangeHistoricTimeSeriesDataAsJson">ReadRangeHistoricTimeSeriesDataAsJson</a></td><td>
Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_ReadRangeHistoricTimeSeriesDataAsXml">ReadRangeHistoricTimeSeriesDataAsXml</a></td><td>
Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_ReadSelectCurrentTimeSeriesDataAsJson">ReadSelectCurrentTimeSeriesDataAsJson</a></td><td>
Reads current time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_ReadSelectCurrentTimeSeriesDataAsXml">ReadSelectCurrentTimeSeriesDataAsXml</a></td><td>
Reads current time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_ReadSelectHistoricTimeSeriesDataAsJson">ReadSelectHistoricTimeSeriesDataAsJson</a></td><td>
Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_ReadSelectHistoricTimeSeriesDataAsJsonPost">ReadSelectHistoricTimeSeriesDataAsJsonPost</a></td><td>
Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_ReadSelectHistoricTimeSeriesDataAsXml">ReadSelectHistoricTimeSeriesDataAsXml</a></td><td>
Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_DataService_SaveSettings">SaveSettings</a></td><td>
Saves web service settings to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Historian_DataServices_DataService">DataService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_WriteTimeSeriesDataAsJson">WriteTimeSeriesDataAsJson</a></td><td>
Writes *data* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_TimeSeriesDataService_WriteTimeSeriesDataAsXml">WriteTimeSeriesDataAsXml</a></td><td>
Writes *data* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.</td></tr></table>&nbsp;
<a href="#timeseriesdataservice-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_Adapter_Disposed">Disposed</a></td><td>
Occurs when <a href="T_GSF_Adapters_Adapter">Adapter</a> is disposed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a></td><td>
Occurs when the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> encounters an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> during execution.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceModel_SelfHostingService_ServiceHostCreated">ServiceHostCreated</a></td><td>
Occurs when the <a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a> has been created with the specified <a href="P_GSF_ServiceModel_SelfHostingService_Endpoints">Endpoints</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceModel_SelfHostingService_ServiceHostStarted">ServiceHostStarted</a></td><td>
Occurs when the <a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a> has can process requests via all of its endpoints.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceModel_SelfHostingService_ServiceProcessException">ServiceProcessException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when processing a request.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a></td><td>
Occurs when the <a href="T_GSF_Adapters_Adapter">Adapter</a> wants to provide a status update.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr></table>&nbsp;
<a href="#timeseriesdataservice-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#timeseriesdataservice-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br /><a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">GSF.Historian.DataServices.SerializableTimeSeriesData</a><br />