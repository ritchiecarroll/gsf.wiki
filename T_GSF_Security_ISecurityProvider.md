# ISecurityProvider Interface
 

Defines a provider of role-based security in applications.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface ISecurityProvider : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
Public Interface ISecurityProvider
	Inherits <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
public interface class ISecurityProvider : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
type ISecurityProvider =  
    interface
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Security.ISecurityProvider = function();
GSF.Security.ISecurityProvider.createInterface('GSF.Security.ISecurityProvider');
```

The ISecurityProvider type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_ApplicationName">ApplicationName</a></td><td>
Gets or sets the name of the application being secured as defined in the backend security data store.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_AuthenticationFailureReason">AuthenticationFailureReason</a></td><td>
Gets an authentication failure reason, if set by the provider when authentication fails.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_CanChangePassword">CanChangePassword</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_ISecurityProvider_ChangePassword">ChangePassword(String, String)</a> operation is supported.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_CanRefreshData">CanRefreshData</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_ISecurityProvider_RefreshData">RefreshData()</a> operation is supported.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_CanResetPassword">CanResetPassword</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_ISecurityProvider_ResetPassword">ResetPassword(String)</a> operation is supported.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_CanUpdateData">CanUpdateData</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_ISecurityProvider_UpdateData">UpdateData()</a> operation is supported.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_ConnectionString">ConnectionString</a></td><td>
Gets or sets the connection string to be used for connection to the backend security data store.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the object is enabled.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_LogEvent">LogEvent</a></td><td>
Gets or sets the <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a> to use for logging security events for the <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a> implementation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_Password">Password</a></td><td>
Gets or sets <a href="P_GSF_Security_ISecurityProvider_SecurePassword">SecurePassword</a> as clear text password.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_PersistSettings">PersistSettings</a></td><td>
Determines whether the object settings are to be persisted to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_SecurePassword">SecurePassword</a></td><td>
Gets or sets the password as a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category name under which the object settings are persisted in the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_ISecurityProvider_UserData">UserData</a></td><td>
Gets the <a href="P_GSF_Security_ISecurityProvider_UserData">UserData</a> object containing information about the user.</td></tr></table>&nbsp;
<a href="#isecurityprovider-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_ISecurityProvider_Authenticate">Authenticate</a></td><td>
Authenticates the user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_ISecurityProvider_ChangePassword">ChangePassword</a></td><td>
Changes user password in the backend data store.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ISupportLifecycle_Initialize">Initialize</a></td><td>
Initializes the state of the object.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_LoadSettings">LoadSettings</a></td><td>
Loads saved settings from the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_ISecurityProvider_RefreshData">RefreshData</a></td><td>
Refreshes the <a href="P_GSF_Security_ISecurityProvider_UserData">UserData</a> from the backend data store.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_ISecurityProvider_ResetPassword">ResetPassword</a></td><td>
Resets user password in the backend data store.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_SaveSettings">SaveSettings</a></td><td>
Saves settings to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_ISecurityProvider_TranslateRole">TranslateRole</a></td><td>
Performs a translation of the specified user *role*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_ISecurityProvider_UpdateData">UpdateData</a></td><td>
Updates the <a href="P_GSF_Security_ISecurityProvider_UserData">UserData</a> in the backend data store.</td></tr></table>&nbsp;
<a href="#isecurityprovider-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a></td><td>
Raised after the source object has been properly disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr></table>&nbsp;
<a href="#isecurityprovider-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Security">GSF.Security Namespace</a><br />