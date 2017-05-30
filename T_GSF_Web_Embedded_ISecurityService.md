# ISecurityService Interface
 

Embedded WCF service contract used for securing external facing WCF services.

**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms586952" target="_blank">XmlSerializerFormatAttribute</a>]
public interface ISecurityService : <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>, 
	<a href="T_GSF_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/ms586952" target="_blank">XmlSerializerFormatAttribute</a>>
Public Interface ISecurityService
	Inherits <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>, <a href="T_GSF_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms586952" target="_blank">XmlSerializerFormatAttribute</a>]
public interface class ISecurityService : <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>, 
	<a href="T_GSF_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ms586952" target="_blank">XmlSerializerFormatAttribute</a>>]
type ISecurityService =  
    interface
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
GSF.Web.Embedded.ISecurityService = function();
GSF.Web.Embedded.ISecurityService.createInterface('GSF.Web.Embedded.ISecurityService');
```

The ISecurityService type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_ContractInterface">ContractInterface</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> of the contract interface implemented by the web service.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_Domain">Domain</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> in which the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> is executing.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the object is enabled.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_Endpoints">Endpoints</a></td><td>
Gets or sets a semicolon delimited list of URIs where the web service can be accessed.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_HostFile">HostFile</a></td><td>
Gets or sets the path to the file where the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> is housed.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_MemoryUsage">MemoryUsage</a></td><td>
Gets the memory utilization of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> in bytes if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>, otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Name">Name</a></td><td>
Gets the name of the object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_PersistSettings">PersistSettings</a></td><td>
Determines whether the object settings are to be persisted to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_ProcessorUsage">ProcessorUsage</a></td><td>
Gets the % processor utilization of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_PublishMetadata">PublishMetadata</a></td><td>
Gets or sets a boolean value that indicates whether web service metadata is to made available at all web service <a href="P_GSF_ServiceModel_ISelfHostingService_Endpoints">Endpoints</a>.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_SecurityPolicy">SecurityPolicy</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> of <a href="http://msdn2.microsoft.com/en-us/library/ms583255" target="_blank">IAuthorizationPolicy</a> to be used for securing all web service <a href="P_GSF_ServiceModel_ISelfHostingService_Endpoints">Endpoints</a>.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_ServiceHost">ServiceHost</a></td><td>
Gets the <a href="P_GSF_ServiceModel_ISelfHostingService_ServiceHost">ServiceHost</a> hosting the web service.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category name under which the object settings are persisted in the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_Singleton">Singleton</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="P_GSF_ServiceModel_ISelfHostingService_ServiceHost">ServiceHost</a> will use the current instance of the web service for processing requests or base the web service instance creation on <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a> specified in its <a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_TypeName">TypeName</a></td><td>
Gets or sets the text representation of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a>'s <a href="P_GSF_Adapters_IAdapter_TypeName">TypeName</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr></table>&nbsp;
<a href="#isecurityservice-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_ISecurityService_Authenticate">Authenticate</a></td><td>
Authenticates a user and caches the security context upon successful authentication for subsequent use.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_ISecurityService_ChangePassword">ChangePassword</a></td><td>
Changes user password.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_ISecurityService_GetUserData">GetUserData</a></td><td>
Returns information about the current user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ISupportLifecycle_Initialize">Initialize</a></td><td>
Initializes the state of the object.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_LoadSettings">LoadSettings</a></td><td>
Loads saved settings from the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_ISecurityService_RefreshUserData">RefreshUserData</a></td><td>
Refreshes and returns information about the current user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_ISecurityService_ResetPassword">ResetPassword</a></td><td>
Resets user password.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_SaveSettings">SaveSettings</a></td><td>
Saves settings to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr></table>&nbsp;
<a href="#isecurityservice-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a></td><td>
Raised after the source object has been properly disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_IAdapter_ExecutionException">ExecutionException</a></td><td>
Occurs when the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> encounters an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> during execution.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceModel_ISelfHostingService_ServiceHostCreated">ServiceHostCreated</a></td><td>
Occurs when the <a href="P_GSF_ServiceModel_ISelfHostingService_ServiceHost">ServiceHost</a> has been created with the specified <a href="P_GSF_ServiceModel_ISelfHostingService_Endpoints">Endpoints</a>.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceModel_ISelfHostingService_ServiceHostStarted">ServiceHostStarted</a></td><td>
Occurs when the <a href="P_GSF_ServiceModel_ISelfHostingService_ServiceHost">ServiceHost</a> can process requests via all of its endpoints.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceModel_ISelfHostingService_ServiceProcessException">ServiceProcessException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when processing a request.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_IAdapter_StatusUpdate">StatusUpdate</a></td><td>
Occurs when the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> wants to provide a status update.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr></table>&nbsp;
<a href="#isecurityservice-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />