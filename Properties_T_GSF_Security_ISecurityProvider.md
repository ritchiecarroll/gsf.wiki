# ISecurityProvider Properties
 

The <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> type exposes the following members.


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
<a href="#isecurityprovider-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Security_ISecurityProvider">ISecurityProvider Interface</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />