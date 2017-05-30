# ServiceBusService Class
 

A service bus for event-based messaging between disjoint systems.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Adapters_Adapter">GSF.Adapters.Adapter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ServiceModel_SelfHostingService">GSF.ServiceModel.SelfHostingService</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ServiceBus.ServiceBusService<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>(InstanceContextMode = <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a>.Single, UseSynchronizationContext = false)]
public class ServiceBusService : <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>, 
	<a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService</a>, <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>, <a href="T_GSF_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>(InstanceContextMode := <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a>.Single, UseSynchronizationContext := false)>
Public Class ServiceBusService
	Inherits <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>
	Implements <a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService</a>, <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>, <a href="T_GSF_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>(InstanceContextMode = <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a>::Single, UseSynchronizationContext = false)]
public ref class ServiceBusService : public <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>, 
	<a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService</a>, <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>, <a href="T_GSF_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>(InstanceContextMode = <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a>.Single, UseSynchronizationContext = false)>]
type ServiceBusService =  
    class
        inherit <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>
        interface <a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService</a>
        interface <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>
        interface <a href="T_GSF_Adapters_IAdapter">IAdapter</a>
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceBus.ServiceBusService = function();

Type.createClass(
	'GSF.ServiceBus.ServiceBusService',
	<a href="T_GSF_ServiceModel_SelfHostingService">GSF.ServiceModel.SelfHostingService</a>,
	<a href="T_GSF_ServiceBus_IServiceBusService">GSF.ServiceBus.IServiceBusService</a>,
	<a href="T_GSF_ServiceModel_ISelfHostingService">GSF.ServiceModel.ISelfHostingService</a>,
	<a href="T_GSF_Adapters_IAdapter">GSF.Adapters.IAdapter</a>,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>,
	<a href="T_GSF_Configuration_IPersistSettings">GSF.Configuration.IPersistSettings</a>);
```

The ServiceBusService type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService__ctor">ServiceBusService</a></td><td>
Initializes a new instance of the ServiceBusService class.</td></tr></table>&nbsp;
<a href="#servicebusservice-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AllowCrossDomainAccess">AllowCrossDomainAccess</a></td><td>
Gets or sets flag that indicates if web services will enable cross-domain access for Silverlight and Flash applications.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AllowedDomainList">AllowedDomainList</a></td><td>
Gets or sets comma separated list of allowed domains when <a href="P_GSF_ServiceModel_SelfHostingService_AllowCrossDomainAccess">AllowCrossDomainAccess</a> is `true`. Use * for domain wildcards, e.g., *.consoto.com.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AutomaticFormatSelectionEnabled">AutomaticFormatSelectionEnabled</a></td><td>
Gets or sets a value that determines if automatic format selection is enabled for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceBus_ServiceBusService_BufferThreshold">BufferThreshold</a></td><td>
Gets or sets the maximum number of <a href="T_GSF_ServiceBus_Message">Message</a>s that can be buffered for distribution by the ServiceBusService before the the oldest buffered <a href="T_GSF_ServiceBus_Message">Message</a>s are discarded to keep memory consumption in check by avoiding <a href="T_GSF_ServiceBus_Message">Message</a> flooding.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_ContractInterface">ContractInterface</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> of the contract interface implemented by the web service.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_DefaultOutgoingRequestFormat">DefaultOutgoingRequestFormat</a></td><td>
Gets and sets the default outgoing request format for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_DefaultOutgoingResponseFormat">DefaultOutgoingResponseFormat</a></td><td>
Gets and sets the default outgoing response format for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Domain">Domain</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> in which the <a href="T_GSF_Adapters_Adapter">Adapter</a> is executing.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceBus_ServiceBusService_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the ServiceBusService is currently enabled.
 (Overrides <a href="P_GSF_ServiceModel_SelfHostingService_Enabled">SelfHostingService.Enabled</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_Endpoints">Endpoints</a></td><td>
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
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceBus_ServiceBusService_ProcessingMode">ProcessingMode</a></td><td>
Gets or sets the <a href="T_GSF_ServiceBus_MessageProcessingMode">MessageProcessingMode</a> used by the ServiceBusService for processing <a href="T_GSF_ServiceBus_Message">Message</a> distribution.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_ProcessorUsage">ProcessorUsage</a></td><td>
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
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceBus_ServiceBusService_Status">Status</a></td><td>
Gets the descriptive status of the ServiceBusService.
 (Overrides <a href="P_GSF_Adapters_Adapter_Status">Adapter.Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_TypeName">TypeName</a></td><td>
Gets or sets the text representation of the <a href="T_GSF_Adapters_Adapter">Adapter</a>'s <a href="P_GSF_Adapters_Adapter_TypeName">TypeName</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_WindowsAuthentication">WindowsAuthentication</a></td><td>
Gets or sets a boolean value that indicates whether Windows Authentication is to be enabled.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr></table>&nbsp;
<a href="#servicebusservice-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_Adapter_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ServiceBusService object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_ServiceModel_SelfHostingService_Dispose">SelfHostingService.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_Adapters_Adapter">Adapter</a> is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_GetClients">GetClients</a></td><td>
Gets a list of all clients connected to the ServiceBusService.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_GetFlashPolicy">GetFlashPolicy</a></td><td>
Gets policy stream for Flash applications.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_GetLatestMessage">GetLatestMessage</a></td><td>
Gets the latest <a href="T_GSF_ServiceBus_Message">Message</a> distributed to the subscribers of the specified *topic*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_GetQueues">GetQueues</a></td><td>
Gets a list of all <a href="T_GSF_ServiceBus_MessageType">Queue</a>s registered on the ServiceBusService.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_GetServiceAddress">GetServiceAddress</a></td><td>
Gets an address where the <a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a> will host the service.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_GetSilverlightPolicy">GetSilverlightPolicy</a></td><td>
Gets policy stream for Silverlight applications.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_GetTopics">GetTopics</a></td><td>
Gets a list of all <a href="T_GSF_ServiceBus_MessageType">Topic</a>s registered on the ServiceBusService.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_GetUnusedPort">GetUnusedPort</a></td><td>
Get an unused port number.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_Initialize">Initialize</a></td><td>
Initializes the ServiceBusService.
 (Overrides <a href="M_GSF_ServiceModel_SelfHostingService_Initialize">SelfHostingService.Initialize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_InitializeServiceHost">InitializeServiceHost</a></td><td>
Initializes the <a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_LoadSettings">LoadSettings</a></td><td>
Loads saved ServiceBusService settings from the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_ServiceModel_SelfHostingService_LoadSettings">SelfHostingService.LoadSettings()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnDisposed">OnDisposed</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_Disposed">Disposed</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnExecutionException">OnExecutionException</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_OnServiceHostCreated">OnServiceHostCreated</a></td><td>
Raises the <a href="E_GSF_ServiceModel_SelfHostingService_ServiceHostCreated">ServiceHostCreated</a> event.
 (Overrides <a href="M_GSF_ServiceModel_SelfHostingService_OnServiceHostCreated">SelfHostingService.OnServiceHostCreated()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_OnServiceHostStarted">OnServiceHostStarted</a></td><td>
Raises the <a href="E_GSF_ServiceModel_SelfHostingService_ServiceHostStarted">ServiceHostStarted</a> event.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_OnServiceProcessException">OnServiceProcessException</a></td><td>
Raises the <a href="E_GSF_ServiceModel_SelfHostingService_ServiceProcessException">ServiceProcessException</a> event.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnStatusUpdate">OnStatusUpdate</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_Publish">Publish</a></td><td>
Sends the *message* to the ServiceBusService for distribution amongst its registered consumers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_Register">Register</a></td><td>
Registers with the ServiceBusService to produce or consume <a href="T_GSF_ServiceBus_Message">Message</a>s.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_SaveSettings">SaveSettings</a></td><td>
Saves ServiceBusService settings to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_ServiceModel_SelfHostingService_SaveSettings">SelfHostingService.SaveSettings()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusService_Unregister">Unregister</a></td><td>
Unregisters a previous registration with the ServiceBusService to produce or consume <a href="T_GSF_ServiceBus_Message">Message</a>s</td></tr></table>&nbsp;
<a href="#servicebusservice-class">Back to Top</a>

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
<a href="#servicebusservice-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceBus_ServiceBusService_DefaultBufferThreshold">DefaultBufferThreshold</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceBus_ServiceBusService_BufferThreshold">BufferThreshold</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ServiceBus_ServiceBusService_DefaultProcessingMode">DefaultProcessingMode</a></td><td>
Specifies the default value for the <a href="P_GSF_ServiceBus_ServiceBusService_ProcessingMode">ProcessingMode</a> property.</td></tr></table>&nbsp;
<a href="#servicebusservice-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#servicebusservice-class">Back to Top</a>

## Examples
This example shows how to host ServiceBusService inside a console application: 
```
using System;
using System.ServiceModel;
using System.ServiceModel.Description;
using System.Threading;
using GSF;
using GSF.ServiceBus;

class Program
{
    static void Main(string[] args)
    {
        // Prompt for security option.
        Console.Write("Enable security (Y/N): ");
        bool enableSecurity = Console.ReadLine().ParseBoolean();

        // Initialize service bus.
        ServiceBusService service = new ServiceBusService();
        service.Singleton = true;
        service.PublishMetadata = true;
        service.PersistSettings = false;
        service.Endpoints = "http.duplex://localhost:4501; net.tcp://locahost:4502";
        if (enableSecurity)
            service.SecurityPolicy = typeof(ServiceBusSecurityPolicy).FullName;
        service.Initialize();

        // Show service bus status.
        if (service.ServiceHost.State == CommunicationState.Opened)
        {
            Console.WriteLine("\r\n{0} is running:", service.GetType().Name);
            foreach (ServiceEndpoint endpoint in service.ServiceHost.Description.Endpoints)
            {
                Console.WriteLine("- {0} ({1})", endpoint.Address, endpoint.Binding.GetType().Name);
            }

            new Thread(delegate() 
                {
                    while (service.ServiceHost.State == CommunicationState.Opened)
                    {
                        Console.WriteLine();
                        Console.WriteLine();
                        Console.WriteLine("Status of {0}:", service.Name);
                        Console.WriteLine(service.Status);
                        Console.Write("Press Enter key to stop...");

                        Thread.Sleep(5000);
                    }
                }).Start();
        }
        else
        {
            Console.WriteLine("\r\n{0} could not be started", service.GetType().Name);
        }

        // Shutdown.
        Console.ReadLine();
        service.Dispose();
    }
}
```
 This example shows how to host ServiceBusService inside a web application: 
```
<?xml version="1.0"?>
<configuration>
  <configSections>
    <section name="categorizedSettings" type="GSF.Configuration.CategorizedSettingsSection, GSF.Core" />
  </configSections>
  <categorizedSettings>
    <serviceBusService>
      <add name="Endpoints" value="" description="Semicolon delimited list of URIs where the web service can be accessed."
        encrypted="false" />
      <add name="Contract" value="GSF.ServiceBus.IServiceBusService, GSF.ServiceBus"
        description="Assembly qualified name of the contract interface implemented by the web service."
        encrypted="false" />
      <add name="Singleton" value="True" description="True if the web service is singleton; otherwise False."
        encrypted="false" />
      <add name="SecurityPolicy" value="" description="Assembly qualified name of the authorization policy to be used for securing the web service."
        encrypted="false" />
      <add name="PublishMetadata" value="True" description="True if the web service metadata is to be published at all the endpoints; otherwise False."
        encrypted="false" />
      <add name="BufferThreshold" value="-1" description="Maximum number of messages that can be queued for distribution before the oldest ones are discarded."
        encrypted="false" />
      <add name="ProcessingMode" value="Sequential" description="Processing mode (Parallel; Sequential) to be used for the distribution of messages."
        encrypted="false" />
    </serviceBusService>
  </categorizedSettings>
  <system.serviceModel>
    <services>
      <service name="GSF.ServiceBus.ServiceBusService">
        <endpoint address="" contract="GSF.ServiceBus.IServiceBusService" binding="wsDualHttpBinding" />
      </service>
    </services>
    <behaviors>
      <serviceBehaviors>
        <behavior>
          <serviceMetadata httpGetEnabled="true" />
          <serviceDebug includeExceptionDetailInFaults="false" />
        </behavior>
      </serviceBehaviors>
    </behaviors>
    <serviceHostingEnvironment multipleSiteBindingsEnabled="true">
      <serviceActivations>
        <add relativeAddress="ServiceBusService.svc" service="GSF.ServiceBus.ServiceBusService, GSF.ServiceBus" />
      </serviceActivations>
    </serviceHostingEnvironment>
  </system.serviceModel>
</configuration>
```
 This example shows how to publish <a href="T_GSF_ServiceBus_Message">Message</a>s to ServiceBusService: 
```
using System;
using System.ServiceModel;
using System.Threading;

class Program : IServiceBusServiceCallback
{
    static void Main(string[] args)
    {
        // NOTE: Service reference to the service bus service must be added to generate the service proxy.

        // Initialize auto-generated service bus service proxy.
        InstanceContext callbackContext = new InstanceContext(new Program());
        ServiceBusServiceClient serviceBusService = new ServiceBusServiceClient(callbackContext, "NetTcpBinding_IServiceBusService");

        // Create registration request for publishing messages.
        RegistrationRequest registration = new RegistrationRequest();
        registration.MessageType = MessageType.Topic;
        registration.MessageName = "Topic.Frequency";
        registration.RegistrationType = RegistrationType.Produce;
        serviceBusService.Register(registration);

        // Start publishing messages to the bus asynchronously.
        new Thread(delegate() 
            {
                Message message = new Message();
                message.Type = registration.MessageType;
                message.Name = registration.MessageName;
                message.Format = "application/octet-stream";

                Random random = new Random(59);
                while (serviceBusService.State == CommunicationState.Opened)
                {
                    message.Time = DateTime.UtcNow;
                    message.Content = BitConverter.GetBytes(random.Next(61));
                    serviceBusService.Publish(message);

                    Thread.Sleep(5000);
                }
            }).Start();

        // Shutdown.
        Console.Write("Press Enter key to stop...");
        Console.ReadLine();
        serviceBusService.Close();
    }

    public void ProcessMessage(Message message)
    {
        // This method will not be invoked since we are not consuming messages.
        throw new NotSupportedException();
    }
}
```
 This example shows how to subscribe to ServiceBusService for receiving <a href="T_GSF_ServiceBus_Message">Message</a>s: 
```
using System;
using System.ServiceModel;

class Program : IServiceBusServiceCallback
{
    static void Main(string[] args)
    {
        // NOTE: Service reference to the service bus service must be added to generate the service proxy.

        // Initialize auto-generated service bus service proxy.
        InstanceContext callbackContext = new InstanceContext(new Program());
        ServiceBusServiceClient serviceBusService = new ServiceBusServiceClient(callbackContext, "NetTcpBinding_IServiceBusService");

        // Subscribe with service bus service to receive messages.
        RegistrationRequest registration = new RegistrationRequest();
        registration.MessageType = MessageType.Topic;
        registration.MessageName = "Topic.Frequency";
        registration.RegistrationType = RegistrationType.Consume;
        serviceBusService.Register(registration);

        // Shutdown.
        Console.WriteLine("Press Enter key to stop...");
        Console.WriteLine();
        Console.ReadLine();
        serviceBusService.Close();
    }

    public void ProcessMessage(Message message)
    {
        if (message.Format != "application/octet-stream")
            Console.WriteLine("Message format '{0}' is not supported", message.Format);
        else
            Console.WriteLine("Message received: {0} Hz", BitConverter.ToInt32(message.Content, 0));
    }
}
```
 This example shows how to monitor ServiceBusService remotely: 
```
using System;
using System.ServiceModel;
using System.Threading;
using GSF;

class Program : IServiceBusServiceCallback
{
    static void Main(string[] args)
    {
        // NOTE: Service reference to the service bus service must be added to generate the service proxy.

        // Initialize auto-generated service bus service proxy.
        InstanceContext callbackContext = new InstanceContext(new Program());
        ServiceBusServiceClient serviceBusService = new ServiceBusServiceClient(callbackContext, "NetTcpBinding_IServiceBusService");
        serviceBusService.ChannelFactory.Open();

        // Start querying service bus service status asynchronously.
        new Thread(delegate()
        {
            while (serviceBusService.State == CommunicationState.Opened)
            {
                Console.Clear();
                Console.WriteLine(new string('-', 79));
                Console.WriteLine("|" + "Service Bus Status".CenterText(77) + "|");
                Console.WriteLine(new string('-', 79));
                Console.WriteLine();

                // Show clients.
                Console.Write("Client ID".PadRight(25));
                Console.Write(" ");
                Console.Write("Connected".PadRight(21));
                Console.Write(" ");
                Console.Write("Msg. Produced".PadRight(15));
                Console.Write(" ");
                Console.Write("Msg. Consumed".PadRight(15));
                Console.WriteLine();
                Console.Write(new string('-', 25));
                Console.Write(" ");
                Console.Write(new string('-', 21));
                Console.Write(" ");
                Console.Write(new string('-', 15));
                Console.Write(" ");
                Console.Write(new string('-', 15));
                Console.WriteLine();
                foreach (ClientInfo client in serviceBusService.GetClients())
                {
                    Console.Write(client.SessionId.TruncateRight(25).PadRight(25));
                    Console.Write(" ");
                    Console.Write(client.ConnectedAt.ToString("MM/dd/yy hh:mm:ss tt").PadRight(21));
                    Console.Write(" ");
                    Console.Write(client.MessagesProduced.ToString().PadRight(15));
                    Console.Write(" ");
                    Console.Write(client.MessagesConsumed.ToString().PadRight(15));
                    Console.WriteLine();
                }
                Console.WriteLine();

                // Show queues.
                Console.Write("Queue Name".PadRight(25));
                Console.Write(" ");
                Console.Write("Producers".PadRight(10));
                Console.Write(" ");
                Console.Write("Consumers".PadRight(10));
                Console.Write(" ");
                Console.Write("Msg. Received".PadRight(15));
                Console.Write(" ");
                Console.Write("Msg. Processed".PadRight(15));
                Console.WriteLine();
                Console.Write(new string('-', 25));
                Console.Write(" ");
                Console.Write(new string('-', 10));
                Console.Write(" ");
                Console.Write(new string('-', 10));
                Console.Write(" ");
                Console.Write(new string('-', 15));
                Console.Write(" ");
                Console.Write(new string('-', 15));
                Console.WriteLine();
                foreach (RegistrationInfo queue in serviceBusService.GetQueues())
                {
                    Console.Write(queue.MessageName.PadRight(25));
                    Console.Write(" ");
                    Console.Write(queue.Producers.Length.ToString().PadRight(15));
                    Console.Write(" ");
                    Console.Write(queue.Consumers.Length.ToString().PadRight(15));
                    Console.Write(" ");
                    Console.Write(queue.MessagesReceived.ToString().PadRight(15));
                    Console.Write(" ");
                    Console.Write(queue.MessagesProcessed.ToString().PadRight(15));
                    Console.WriteLine();
                }
                Console.WriteLine();

                // Show topics.
                Console.Write("Topic Name".PadRight(25));
                Console.Write(" ");
                Console.Write("Producers".PadRight(10));
                Console.Write(" ");
                Console.Write("Consumers".PadRight(10));
                Console.Write(" ");
                Console.Write("Msg. Received".PadRight(15));
                Console.Write(" ");
                Console.Write("Msg. Processed".PadRight(15));
                Console.WriteLine();
                Console.Write(new string('-', 25));
                Console.Write(" ");
                Console.Write(new string('-', 10));
                Console.Write(" ");
                Console.Write(new string('-', 10));
                Console.Write(" ");
                Console.Write(new string('-', 15));
                Console.Write(" ");
                Console.Write(new string('-', 15));
                Console.WriteLine();
                foreach (RegistrationInfo topic in serviceBusService.GetTopics())
                {
                    Console.Write(topic.MessageName.PadRight(25));
                    Console.Write(" ");
                    Console.Write(topic.Producers.Length.ToString().PadRight(15));
                    Console.Write(" ");
                    Console.Write(topic.Consumers.Length.ToString().PadRight(15));
                    Console.Write(" ");
                    Console.Write(topic.MessagesReceived.ToString().PadRight(15));
                    Console.Write(" ");
                    Console.Write(topic.MessagesProcessed.ToString().PadRight(15));
                    Console.WriteLine();
                }
                Console.WriteLine();
                Console.Write("Press Enter key to stop...");

                Thread.Sleep(5000);
            }
        }).Start();

        // Shutdown.
        Console.ReadLine();
        serviceBusService.Close();
    }

    public void ProcessMessage(Message message)
    {
        // This method will not be invoked since we are not consuming messages.
        throw new NotSupportedException();
    }
}
```


## See Also


#### Reference
<a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br /><a href="T_GSF_ServiceBus_Message">GSF.ServiceBus.Message</a><br /><a href="T_GSF_ServiceBus_ClientInfo">GSF.ServiceBus.ClientInfo</a><br /><a href="T_GSF_ServiceBus_RegistrationInfo">GSF.ServiceBus.RegistrationInfo</a><br /><a href="T_GSF_ServiceBus_RegistrationRequest">GSF.ServiceBus.RegistrationRequest</a><br /><a href="T_GSF_ServiceBus_ServiceBusSecurityPolicy">GSF.ServiceBus.ServiceBusSecurityPolicy</a><br />