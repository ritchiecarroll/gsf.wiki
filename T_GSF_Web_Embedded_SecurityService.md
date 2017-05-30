# SecurityService Class
 

Embedded WCF service that can be used for securing applications using role-based security.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Adapters_Adapter">GSF.Adapters.Adapter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ServiceModel_SelfHostingService">GSF.ServiceModel.SelfHostingService</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Embedded.SecurityService<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms588069" target="_blank">AspNetCompatibilityRequirementsAttribute</a>(RequirementsMode = <a href="http://msdn2.microsoft.com/en-us/library/ms588073" target="_blank">AspNetCompatibilityRequirementsMode</a>.Allowed)]
public class SecurityService : <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>, 
	<a href="T_GSF_Web_Embedded_ISecurityService">ISecurityService</a>, <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>, <a href="T_GSF_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms588069" target="_blank">AspNetCompatibilityRequirementsAttribute</a>(RequirementsMode := <a href="http://msdn2.microsoft.com/en-us/library/ms588073" target="_blank">AspNetCompatibilityRequirementsMode</a>.Allowed)>
Public Class SecurityService
	Inherits <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>
	Implements <a href="T_GSF_Web_Embedded_ISecurityService">ISecurityService</a>, <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>, <a href="T_GSF_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms588069" target="_blank">AspNetCompatibilityRequirementsAttribute</a>(RequirementsMode = <a href="http://msdn2.microsoft.com/en-us/library/ms588073" target="_blank">AspNetCompatibilityRequirementsMode</a>::Allowed)]
public ref class SecurityService : public <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>, 
	<a href="T_GSF_Web_Embedded_ISecurityService">ISecurityService</a>, <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>, <a href="T_GSF_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms588069" target="_blank">AspNetCompatibilityRequirementsAttribute</a>(RequirementsMode = <a href="http://msdn2.microsoft.com/en-us/library/ms588073" target="_blank">AspNetCompatibilityRequirementsMode</a>.Allowed)>]
type SecurityService =  
    class
        inherit <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>
        interface <a href="T_GSF_Web_Embedded_ISecurityService">ISecurityService</a>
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
GSF.Web.Embedded.SecurityService = function();

Type.createClass(
	'GSF.Web.Embedded.SecurityService',
	<a href="T_GSF_ServiceModel_SelfHostingService">GSF.ServiceModel.SelfHostingService</a>,
	<a href="T_GSF_Web_Embedded_ISecurityService">GSF.Web.Embedded.ISecurityService</a>,
	<a href="T_GSF_ServiceModel_ISelfHostingService">GSF.ServiceModel.ISelfHostingService</a>,
	<a href="T_GSF_Adapters_IAdapter">GSF.Adapters.IAdapter</a>,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>,
	<a href="T_GSF_Configuration_IPersistSettings">GSF.Configuration.IPersistSettings</a>);
```

The SecurityService type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_SecurityService__ctor">SecurityService</a></td><td>
Initializes a new instance of the SecurityService class</td></tr></table>&nbsp;
<a href="#securityservice-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AllowCrossDomainAccess">AllowCrossDomainAccess</a></td><td>
Gets or sets flag that indicates if web services will enable cross-domain access for Silverlight and Flash applications.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AllowedDomainList">AllowedDomainList</a></td><td>
Gets or sets comma separated list of allowed domains when <a href="P_GSF_ServiceModel_SelfHostingService_AllowCrossDomainAccess">AllowCrossDomainAccess</a> is `true`. Use * for domain wildcards, e.g., *.consoto.com.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AutomaticFormatSelectionEnabled">AutomaticFormatSelectionEnabled</a></td><td>
Gets or sets a value that determines if automatic format selection is enabled for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_ContractInterface">ContractInterface</a></td><td>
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
<a href="#securityservice-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_SecurityService_Authenticate">Authenticate</a></td><td>
Authenticates a user and caches the security context upon successful authentication for subsequent use.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_SecurityService_ChangePassword">ChangePassword</a></td><td>
Changes user password.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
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
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_SecurityService_GetUserData">GetUserData</a></td><td>
Returns information about the current user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_Initialize">Initialize</a></td><td>
Initializes the web service.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_InitializeServiceHost">InitializeServiceHost</a></td><td>
Initializes the <a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_LoadSettings">LoadSettings</a></td><td>
Loads saved web service settings from the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnDisposed">OnDisposed</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_Disposed">Disposed</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnExecutionException">OnExecutionException</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_OnServiceHostCreated">OnServiceHostCreated</a></td><td>
Raises the <a href="E_GSF_ServiceModel_SelfHostingService_ServiceHostCreated">ServiceHostCreated</a> event.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_OnServiceHostStarted">OnServiceHostStarted</a></td><td>
Raises the <a href="E_GSF_ServiceModel_SelfHostingService_ServiceHostStarted">ServiceHostStarted</a> event.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_OnServiceProcessException">OnServiceProcessException</a></td><td>
Raises the <a href="E_GSF_ServiceModel_SelfHostingService_ServiceProcessException">ServiceProcessException</a> event.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnStatusUpdate">OnStatusUpdate</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_SecurityService_RefreshUserData">RefreshUserData</a></td><td>
Refreshes and returns information about the current user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_SecurityService_ResetPassword">ResetPassword</a></td><td>
Resets user password.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_SelfHostingService_SaveSettings">SaveSettings</a></td><td>
Saves web service settings to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#securityservice-class">Back to Top</a>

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
<a href="#securityservice-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#securityservice-class">Back to Top</a>

## Remarks
This list shows the endpoints exposed by SecurityService:
&nbsp;<table><tr><th>URI</th><th>Protocol</th></tr><tr><td><b>~/SecurityService.svc/soap</b></td><td>SOAP 1.1</td></tr><tr><td><b>~/SecurityService.svc/rest</b></td><td>REST</td></tr></table>

## Examples
This example shows how to consume the REST endpoint of SecurityService using <a href="http://jquery.com/" target="_blank">jQuery</a>: 
```
<script src="jquery.js" type="text/javascript" />
<script language="javascript" type="text/javascript">
    $(document).ready(function () { login(); });

    function login() {
        $.get("SecurityService.svc/rest/getuserdata", loginCallback);
    }

    function loginCallback(data) {
        var user = new UserData(data);
        if (!user.isAuthenticated) {
            alert('Access is denied.');
        }
        else {
            alert('Welcome ' + user.firstName + '!');
        }
    }

    function UserData(xml) {
        this.username = $(xml).find('Username').text();
        this.password = $(xml).find('Password').text();
        this.firstName = $(xml).find('FirstName').text();
        this.lastName = $(xml).find('LastName').text();
        this.companyName = $(xml).find('CompanyName').text();
        this.phoneNumber = $(xml).find('PhoneNumber').text();
        this.emailAddress = $(xml).find('EmailAddress').text();
        this.securityQuestion = $(xml).find('SecurityQuestion').text();
        this.securityAnswer = $(xml).find('SecurityAnswer').text();
        this.passwordChangeDateTime = $(xml).find('PasswordChangeDateTime').text();
        this.accountCreatedDateTime = $(xml).find('AccountCreatedDateTime').text();
        this.isDefined = $(xml).find('IsDefined').text() === 'true';
        this.isExternal = $(xml).find('IsExternal').text() === 'true';
        this.isDisabled = $(xml).find('IsDisabled').text() === 'true';
        this.isLockedOut = $(xml).find('IsLockedOut').text() === 'true';
        this.isAuthenticated = $(xml).find('IsAuthenticated').text() === 'true';
        // Retrieve user groups.
        this.groups = groups = new Array();
        $(xml).find('Group').each(function () { groups.push($(this).text()); });
        // Retrieve user roles.
        this.roles = roles = new Array();
        $(xml).find('Role').each(function () { roles.push($(this).text()); });
    }
</script>
```


## See Also


#### Reference
<a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />