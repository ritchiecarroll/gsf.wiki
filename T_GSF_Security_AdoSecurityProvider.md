# AdoSecurityProvider Class
 

Represents an <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> that uses ADO.NET data source (SQL Server, MySQL, Oracle, etc.) for its backend data store and authenticates internal users against Active Directory and external users against the database.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Security_SecurityProviderBase">GSF.Security.SecurityProviderBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Security_LdapSecurityProvider">GSF.Security.LdapSecurityProvider</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Security.AdoSecurityProvider<br />
**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class AdoSecurityProvider : <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>
```

**VB**<br />
``` VB
Public Class AdoSecurityProvider
	Inherits <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>
```

**C++**<br />
``` C++
public ref class AdoSecurityProvider : public <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>
```

**F#**<br />
``` F#
type AdoSecurityProvider =  
    class
        inherit <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Security.AdoSecurityProvider = function();

Type.createClass(
	'GSF.Security.AdoSecurityProvider',
	<a href="T_GSF_Security_LdapSecurityProvider">GSF.Security.LdapSecurityProvider</a>);
```

The AdoSecurityProvider type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_AdoSecurityProvider__ctor">AdoSecurityProvider(String)</a></td><td>
Initializes a new instance of the AdoSecurityProvider class.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_AdoSecurityProvider__ctor_1">AdoSecurityProvider(String, Boolean, Boolean, Boolean, Boolean)</a></td><td>
Initializes a new instance of the AdoSecurityProvider class.</td></tr></table>&nbsp;
<a href="#adosecurityprovider-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_ApplicationName">ApplicationName</a></td><td>
Gets or sets the name of the application being secured as defined in the backend security datastore.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_AuthenticationFailureReason">AuthenticationFailureReason</a></td><td>
Gets or allows derived classes to set an authentication failure reason.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_LdapSecurityProvider_CacheMaximumRetryAttempts">CacheMaximumRetryAttempts</a></td><td>
Gets or sets the maximum retry attempts allowed for loading offline user data cache.
 (Inherited from <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_LdapSecurityProvider_CacheRetryDelayInterval">CacheRetryDelayInterval</a></td><td>
Gets or sets the wait interval (in milliseconds) before retrying load of offline user data cache.
 (Inherited from <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_CanChangePassword">CanChangePassword</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_SecurityProviderBase_ChangePassword">ChangePassword(String, String)</a> operation is supported.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_CanRefreshData">CanRefreshData</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_SecurityProviderBase_RefreshData">RefreshData()</a> operation is supported.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_CanResetPassword">CanResetPassword</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_SecurityProviderBase_ResetPassword">ResetPassword(String)</a> operation is supported.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_AdoSecurityProvider_CanUpdateData">CanUpdateData</a></td><td>
Gets a boolean value that indicates whether <a href="M_GSF_Security_SecurityProviderBase_UpdateData">UpdateData()</a> operation is supported.
 (Overrides <a href="P_GSF_Security_SecurityProviderBase_CanUpdateData">SecurityProviderBase.CanUpdateData</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_ConnectionString">ConnectionString</a></td><td>
Gets or sets the connection string to be used for connection to the backend security datastore.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the security provider is currently enabled.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_LdapSecurityProvider_EnableOfflineCaching">EnableOfflineCaching</a></td><td>
Gets or sets a boolean value that indicates whether user information is to be cached for offline authentication.
 (Inherited from <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Security_SecurityProviderBase_Initialized">Initialized</a></td><td>
Gets current intialization state.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_AdoSecurityProvider_LastException">LastException</a></td><td>
Gets last exception reported by the AdoSecurityProvider.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_LogEvent">LogEvent</a></td><td>
Gets or sets the <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a> to use for logging security events for the <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a> implementation.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_Password">Password</a></td><td>
Gets or sets <a href="P_GSF_Security_SecurityProviderBase_SecurePassword">SecurePassword</a> as clear text password.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether security provider settings are to be saved to the config file.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_SecurePassword">SecurePassword</a></td><td>
Gets or sets the password as a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which security provider settings are to be saved to the config file if the <a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a></td><td>
Gets the <a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a> object containing information about the user.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_LdapSecurityProvider_WindowsPrincipal">WindowsPrincipal</a></td><td>
Gets the original <a href="P_GSF_Security_LdapSecurityProvider_WindowsPrincipal">WindowsPrincipal</a> of the user if the user exists in Active Directory.
 (Inherited from <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a>.)</td></tr></table>&nbsp;
<a href="#adosecurityprovider-class">Back to Top</a>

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
<a href="#adosecurityprovider-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Security_SecurityProviderBase_Disposed">Disposed</a></td><td>
Occurs when the class has been disposed.
 (Inherited from <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a>.)</td></tr></table>&nbsp;
<a href="#adosecurityprovider-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Security_AdoSecurityProvider_DefaultNodeID">DefaultNodeID</a></td><td>
Gets current default Node ID for security.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Security_AdoSecurityProvider_DefaultPasswordRequirementsError">DefaultPasswordRequirementsError</a></td><td>
Default error message displayed when databases users fail regular expression test.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Security_AdoSecurityProvider_DefaultPasswordRequirementsRegex">DefaultPasswordRequirementsRegex</a></td><td>
Default regular expression used to validate new database user passwords.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Security_AdoSecurityProvider_ProviderID">ProviderID</a></td><td>
Defines the provider ID for the AdoSecurityProvider.</td></tr></table>&nbsp;
<a href="#adosecurityprovider-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#adosecurityprovider-class">Back to Top</a>

## Remarks
Minimum expected table schema for ADO Security Provider: 
```
CREATE TABLE UserAccount
(
    ID UNIQUEINDENTIFIER NOT NULL DEFAULT NEWID(),
    Name VARCHAR(200) NOT NULL,
    Password VARCHAR(200) DEFAULT NULL,
    FirstName VARCHAR(200) DEFAULT NULL,
    LastName VARCHAR(200) DEFAULT NULL,
    Phone VARCHAR(200) DEFAULT NULL,
    Email VARCHAR(200) DEFAULT NULL,
    LockedOut TINYINT NOT NULL DEFAULT 0,
    UseADAuthentication TINYINT NOT NULL DEFAULT 1,
    ChangePasswordOn DATETIME DEFAULT NULL,
    CONSTRAINT PK_UserAccount PRIMARY KEY (ID ASC),
    CONSTRAINT IX_UserAccount UNIQUE KEY (Name)
);

CREATE TABLE SecurityGroup
(
    ID UNIQUEINDENTIFIER NOT NULL DEFAULT NEWID(),
    Name VARCHAR(200) NOT NULL,
    CONSTRAINT PK_SecurityGroup PRIMARY KEY (ID ASC),
    CONSTRAINT IX_SecurityGroup UNIQUE KEY (Name)
);

CREATE TABLE SecurityGroupUserAccount
(
    SecurityGroupID UNIQUEINDENTIFIER NOT NULL,
    UserAccountID UNIQUEINDENTIFIER NOT NULL
);

CREATE TABLE ApplicationRole
(
    ID UNIQUEINDENTIFIER NOT NULL DEFAULT NEWID(),
    Name VARCHAR(200) NOT NULL,
    NodeID UNIQUEINDENTIFIER NOT NULL,
    CONSTRAINT PK_ApplicationRole PRIMARY KEY (ID ASC),
    CONSTRAINT IX_ApplicationRole UNIQUE KEY (NodeID, Name)
);

CREATE TABLE ApplicationRoleUserAccount
(
    ApplicationRoleID UNIQUEINDENTIFIER NOT NULL,
    UserAccountID UNIQUEINDENTIFIER NOT NULL  
);

CREATE TABLE ApplicationRoleSecurityGroup
(
    ApplicationRoleID UNIQUEINDENTIFIER NOT NULL,
    SecurityGroupID UNIQUEINDENTIFIER NOT NULL  
);
```


## Examples
Required config file entries (automatically added): 
```
<?xml version="1.0"?>
<configuration>
  <configSections>
    <section name="categorizedSettings" type="GSF.Configuration.CategorizedSettingsSection, GSF.Core" />
  </configSections>
  <categorizedSettings>
    <securityProvider>
      <add name="ProviderType" value="GSF.Security.AdoSecurityProvider, GSF.Security" description="The type to be used for enforcing security."
        encrypted="false" />
      <add name="UserCacheTimeout" value="5" description="Defines the timeout, in whole minutes, for a user's provider cache. Any value less than 1 will cause cache reset every minute."
        encrypted="false" />
      <add name="ConnectionString" value="Eval(systemSettings.ConnectionString)" description="Configuration database connection string"
        encrypted="false"/>
      <add name="DataProviderString" value="Eval(systemSettings.DataProviderString)" description="Configuration database ADO.NET data provider assembly type creation string"
        encrypted="false"/>    
      <add name="LdapPath" value="" description="Specifies the LDAP path used to initialize the security provider."
        encrypted="false" />
      <add name="ApplicationName" value="SEC_APP" description="Name of the application being secured."
        encrypted="false" />
      <add name="IncludedResources" value="*=*" description="Semicolon delimited list of resources to be secured along with role names."
        encrypted="false" />
      <add name="ExcludedResources" value="" description="Semicolon delimited list of resources to be excluded from being secured."
        encrypted="false" />    
      <add name="NotificationSmtpServer" value="localhost" description="SMTP server to be used for sending out email notification messages."
        encrypted="false" />
      <add name="NotificationSenderEmail" value="sender@company.com" description="Email address of the sender of email notification messages." 
        encrypted="false" />
      <add name="CacheRetryDelayInterval" value="200" description="Wait interval, in milliseconds, before retrying load of user data cache."
        encrypted="false"/>
      <add name="CacheMaximumRetryAttempts" value="10" description="Maximum retry attempts allowed for loading user data cache."
        encrypted="false"/>
      <add name="EnableOfflineCaching" value="True" description="True to enable caching of user information for authentication in offline state, otherwise False."
        encrypted="false"/>
      <add name="PasswordRequirementsRegex" value="^.*(?=.{8,})(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).*$" description="Regular expression used to validate new passwords for database users."
        encrypted="false" />
      <add name="PasswordRequirementsError" value="Invalid Password: Password must be at least 8 characters; must contain at least 1 number, 1 upper case letter, and 1 lower case letter" description="Error message to be displayed when new database user password fails regular expression test."
        encrypted="false" />
    </securityProvider>
    <activeDirectory>
      <add name="PrivilegedDomain" value="" description="Domain of privileged domain user account."
        encrypted="false" />
      <add name="PrivilegedUserName" value="" description="Username of privileged domain user account."
        encrypted="false" />
      <add name="PrivilegedPassword" value="" description="Password of privileged domain user account."
        encrypted="true" />
    </activeDirectory>
  </categorizedSettings>
</configuration>
```


## See Also


#### Reference
<a href="N_GSF_Security">GSF.Security Namespace</a><br />