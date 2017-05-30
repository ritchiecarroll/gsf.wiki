# SecurityProviderBase Properties
 

The <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_ApplicationName">ApplicationName</a></td><td>
Gets or sets the name of the application being secured as defined in the backend security datastore.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_AuthenticationFailureReason">AuthenticationFailureReason</a></td><td>
Gets or allows derived classes to set an authentication failure reason.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_CanChangePassword">CanChangePassword</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_SecurityProviderBase_ChangePassword">ChangePassword(String, String)</a> operation is supported.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_CanRefreshData">CanRefreshData</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_SecurityProviderBase_RefreshData">RefreshData()</a> operation is supported.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_CanResetPassword">CanResetPassword</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_SecurityProviderBase_ResetPassword">ResetPassword(String)</a> operation is supported.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_CanUpdateData">CanUpdateData</a></td><td>
Geta a boolean value that indicates whether <a href="M_GSF_Security_SecurityProviderBase_UpdateData">UpdateData()</a> operation is supported.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_ConnectionString">ConnectionString</a></td><td>
Gets or sets the connection string to be used for connection to the backend security datastore.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the security provider is currently enabled.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Security_SecurityProviderBase_Initialized">Initialized</a></td><td>
Gets current intialization state.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_LogEvent">LogEvent</a></td><td>
Gets or sets the <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a> to use for logging security events for the <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a> implementation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_Password">Password</a></td><td>
Gets or sets <a href="P_GSF_Security_SecurityProviderBase_SecurePassword">SecurePassword</a> as clear text password.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether security provider settings are to be saved to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_SecurePassword">SecurePassword</a></td><td>
Gets or sets the password as a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which security provider settings are to be saved to the config file if the <a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a></td><td>
Gets the <a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a> object containing information about the user.</td></tr></table>&nbsp;
<a href="#securityproviderbase-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />