# AdoSecurityProvider Methods
 

The <a href="T_GSF_Security_AdoSecurityProvider">AdoSecurityProvider</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_AdoSecurityProvider_Authenticate">Authenticate</a></td><td>
Authenticates the user.
 (Overrides <a href="M_GSF_Security_LdapSecurityProvider_Authenticate">LdapSecurityProvider.Authenticate(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_AdoSecurityProvider_ChangePassword">ChangePassword</a></td><td>
Changes user password in the backend data store.
 (Overrides <a href="M_GSF_Security_LdapSecurityProvider_ChangePassword">LdapSecurityProvider.ChangePassword(String, String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the security provider.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_SecurityProviderBase_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the security provider and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_AdoSecurityProvider_ExtractSecurityContext">ExtractSecurityContext</a></td><td>
Extracts the current security context from the database.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_SecurityProviderBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the security provider is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_AdoSecurityProvider_GetLdapPath">GetLdapPath</a></td><td>
Gets the LDAP path.
 (Overrides <a href="M_GSF_Security_LdapSecurityProvider_GetLdapPath">LdapSecurityProvider.GetLdapPath()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_Initialize">Initialize</a></td><td>
Initializes the security provider.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_AdoSecurityProvider_LoadSettings">LoadSettings</a></td><td>
Loads saved security provider settings from the config file if the <a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Security_LdapSecurityProvider_LoadSettings">LdapSecurityProvider.LoadSettings()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_AdoSecurityProvider_LogAuthenticationAttempt">LogAuthenticationAttempt</a></td><td>
Logs user authentication attempt.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_AdoSecurityProvider_LogError">LogError</a></td><td>
Logs information about an encountered exception to the backend data store.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_AdoSecurityProvider_RefreshData">RefreshData()</a></td><td>
Refreshes the <a href="T_GSF_Security_UserData">UserData</a>.
 (Overrides <a href="M_GSF_Security_LdapSecurityProvider_RefreshData">LdapSecurityProvider.RefreshData()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_LdapSecurityProvider_RefreshData_1">RefreshData(List(String), Int32)</a></td><td>
Refreshes the <a href="T_GSF_Security_UserData">UserData</a> from the backend data store loading user groups into desired collection.
 (Inherited from <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_LdapSecurityProvider_ResetPassword">ResetPassword</a></td><td>
Resets user password in the backend data store.
 (Inherited from <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_LdapSecurityProvider_SaveSettings">SaveSettings</a></td><td>
Saves <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a> settings to the config file if the <a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_LdapSecurityProvider_TranslateRole">TranslateRole</a></td><td>
Performs a translation of the specified user *role*.
 (Inherited from <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_LdapSecurityProvider_UpdateData">UpdateData</a></td><td>
Updates the <a href="T_GSF_Security_UserData">UserData</a> in the backend data store.
 (Inherited from <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>.)</td></tr></table>&nbsp;
<a href="#adosecurityprovider-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#adosecurityprovider-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Security_AdoSecurityProvider">AdoSecurityProvider Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />