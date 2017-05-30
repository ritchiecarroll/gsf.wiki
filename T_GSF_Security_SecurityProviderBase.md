# SecurityProviderBase Class
 

Base class for a provider of role-based security in applications.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Security.SecurityProviderBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Security_LdapSecurityProvider">GSF.Security.LdapSecurityProvider</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class SecurityProviderBase : <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>, 
	<a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
Public MustInherit Class SecurityProviderBase
	Implements <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
public ref class SecurityProviderBase abstract : <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>, 
	<a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type SecurityProviderBase =  
    class
        interface <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityProviderBase = function();

Type.createClass(
	'GSF.Security.SecurityProviderBase',
	null,
	<a href="T_GSF_Security_ISecurityProvider">GSF.Security.ISecurityProvider</a>,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_Configuration_IPersistSettings">GSF.Configuration.IPersistSettings</a>);
```

The SecurityProviderBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_SecurityProviderBase__ctor">SecurityProviderBase</a></td><td>
Initializes a new instance of the security provider.</td></tr></table>&nbsp;
<a href="#securityproviderbase-class">Back to Top</a>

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
Gets or sets the <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a> to use for logging security events for the SecurityProviderBase implementation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_Password">Password</a></td><td>
Gets or sets <a href="P_GSF_Security_SecurityProviderBase_SecurePassword">SecurePassword</a> as clear text password.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether security provider settings are to be saved to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_SecurePassword">SecurePassword</a></td><td>
Gets or sets the password as a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which security provider settings are to be saved to the config file if the <a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a></td><td>
Gets the <a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a> object containing information about the user.</td></tr></table>&nbsp;
<a href="#securityproviderbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_Authenticate">Authenticate</a></td><td>
When overridden in a derived class, authenticates the user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_ChangePassword">ChangePassword</a></td><td>
When overridden in a derived class, changes user password in the backend datastore.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the security provider.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_SecurityProviderBase_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the security provider and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_SecurityProviderBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the security provider is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_Initialize">Initialize</a></td><td>
Initializes the security provider.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_LoadSettings">LoadSettings</a></td><td>
Loads saved security provider settings from the config file if the <a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_RefreshData">RefreshData</a></td><td>
When overridden in a derived class, refreshes the <a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a> from the backend datastore.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_ResetPassword">ResetPassword</a></td><td>
When overridden in a derived class, resets user password in the backend datastore.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_SaveSettings">SaveSettings</a></td><td>
Saves security provider settings to the config file if the <a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_TranslateRole">TranslateRole</a></td><td>
Performs a translation of the specified user *role*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityProviderBase_UpdateData">UpdateData</a></td><td>
When overridden in a derived class, updates the <a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a> in the backend datastore.</td></tr></table>&nbsp;
<a href="#securityproviderbase-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Security_SecurityProviderBase_Disposed">Disposed</a></td><td>
Occurs when the class has been disposed.</td></tr></table>&nbsp;
<a href="#securityproviderbase-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Security_SecurityProviderBase_DefaultApplicationName">DefaultApplicationName</a></td><td>
Specifies the default value for the <a href="P_GSF_Security_SecurityProviderBase_ApplicationName">ApplicationName</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Security_SecurityProviderBase_DefaultConnectionString">DefaultConnectionString</a></td><td>
Specifies the default value for the <a href="P_GSF_Security_SecurityProviderBase_ConnectionString">ConnectionString</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Security_SecurityProviderBase_DefaultPersistSettings">DefaultPersistSettings</a></td><td>
Specifies the default value for the <a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Security_SecurityProviderBase_DefaultSettingsCategory">DefaultSettingsCategory</a></td><td>
Specifies the default value for the <a href="P_GSF_Security_SecurityProviderBase_SettingsCategory">SettingsCategory</a> property.</td></tr></table>&nbsp;
<a href="#securityproviderbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#securityproviderbase-class">Back to Top</a>

## Examples
This examples shows how to extend SecurityProviderBase to use a flat-file for the security data store: 
```
using System.Data;
using System.IO;
using GSF;
using GSF.Data;
using GSF.IO;
using GSF.Security;

namespace CustomSecurity
{
    public class FlatFileSecurityProvider : SecurityProviderBase
    {
        private const int LeastPrivilegedLevel = 5;

        public FlatFileSecurityProvider(string username)
            : base(username)
        {
        }

        public override bool RefreshData()
        {
            // Check for a valid username.
            if (string.IsNullOrEmpty(UserData.Username))
                return false;

            // Check if a file name is specified.
            if (string.IsNullOrEmpty(ConnectionString))
                return false;

            // Check if file exist on file system.
            string file = FilePath.GetAbsolutePath(ConnectionString);
            if (!File.Exists(file))
                return false;

            // Read the data from the specified file.
            DataTable data = File.ReadAllText(file).ToDataTable(",", true);
            DataRow[] user = data.Select(string.Format("Username = '{0}'", UserData.Username));
            if (user.Length > 0)
            {
                // User exists in the specified file.
                UserData.IsDefined = true;
                UserData.Password = user[0]["Password"].ToNonNullString();

                for (int i = LeastPrivilegedLevel; i >= int.Parse(user[0]["Level"].ToNonNullString()); i--)
                {
                    UserData.Roles.Add(i.ToString());
                }
            }

            return true;
        }

        public override bool Authenticate(string password)
        {
            // Compare password hashes to authenticate.
            return (UserData.Password == SecurityProviderUtility.EncryptPassword(password));
        }
    }
}
```
 Config file entries that go along with the above example: 
```
<?xml version="1.0"?>
<configuration>
  <configSections>
    <section name="categorizedSettings" type="GSF.Configuration.CategorizedSettingsSection, GSF.Core" />
  </configSections>
  <categorizedSettings>
    <securityProvider>
      <add name="ApplicationName" value="SEC_APP" description="Name of the application being secured as defined in the backend security datastore."
        encrypted="false" />
      <add name="ConnectionString" value="Security.csv" description="Connection string to be used for connection to the backend security datastore."
        encrypted="false" />
      <add name="ProviderType" value="CustomSecurity.FlatFileSecurityProvider, CustomSecurity"
        description="The type to be used for enforcing security." encrypted="false" />
      <add name="IncludedResources" value="*=*" description="Semicolon delimited list of resources to be secured along with role names."
        encrypted="false" />
      <add name="ExcludedResources" value="" description="Semicolon delimited list of resources to be excluded from being secured."
        encrypted="false" />
      <add name="NotificationSmtpServer" value="localhost" description="SMTP server to be used for sending out email notification messages."
        encrypted="false" />
      <add name="NotificationSenderEmail" value="sender@company.com" description="Email address of the sender of email notification messages." 
        encrypted="false" />
    </securityProvider>
  </categorizedSettings>
</configuration>
```


## See Also


#### Reference
<a href="N_GSF_Security">GSF.Security Namespace</a><br /><a href="T_GSF_Security_SecurityIdentity">GSF.Security.SecurityIdentity</a><br /><a href="T_GSF_Security_SecurityPrincipal">GSF.Security.SecurityPrincipal</a><br />