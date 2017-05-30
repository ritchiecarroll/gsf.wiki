# ServiceBusSecurityPolicy Class
 

Represents an <a href="http://msdn2.microsoft.com/en-us/library/ms583255" target="_blank">authorization policy</a> that can be used for enabling role-based security on <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_ServiceModel_SecurityPolicy">GSF.ServiceModel.SecurityPolicy</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.ServiceBus.ServiceBusSecurityPolicy<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ServiceBusSecurityPolicy : <a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a>
```

**VB**<br />
``` VB
Public Class ServiceBusSecurityPolicy
	Inherits <a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a>
```

**C++**<br />
``` C++
public ref class ServiceBusSecurityPolicy : public <a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a>
```

**F#**<br />
``` F#
type ServiceBusSecurityPolicy =  
    class
        inherit <a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceBus.ServiceBusSecurityPolicy = function();

Type.createClass(
	'GSF.ServiceBus.ServiceBusSecurityPolicy',
	<a href="T_GSF_ServiceModel_SecurityPolicy">GSF.ServiceModel.SecurityPolicy</a>);
```

The ServiceBusSecurityPolicy type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ServiceBusSecurityPolicy__ctor">ServiceBusSecurityPolicy</a></td><td>
Initializes a new instance of the ServiceBusSecurityPolicy class</td></tr></table>&nbsp;
<a href="#servicebussecuritypolicy-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SecurityPolicy_Id">Id</a></td><td>
Gets the identifier of this <a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a> instance.
 (Inherited from <a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SecurityPolicy_Issuer">Issuer</a></td><td>
Gets a claim set that represents the issuer of this <a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a>.)</td></tr></table>&nbsp;
<a href="#servicebussecuritypolicy-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_SecurityPolicy_Evaluate">Evaluate</a></td><td>
Evaluates the *evaluationContext* and initializes security.
 (Inherited from <a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceBus_ServiceBusSecurityPolicy_GetResourceName">GetResourceName</a></td><td>
Gets the name of resource being accessed.
 (Overrides <a href="M_GSF_ServiceModel_SecurityPolicy_GetResourceName">SecurityPolicy.GetResourceName()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#servicebussecuritypolicy-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#servicebussecuritypolicy-class">Back to Top</a>

## Examples
This example shows the required config file entries when securing <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>: 
```
<?xml version="1.0"?>
<configuration>
  <configSections>
    <section name="categorizedSettings" type="GSF.Configuration.CategorizedSettingsSection, GSF.Core" />
  </configSections>
  <categorizedSettings>
    <securityProvider>
      <add name="ApplicationName" value="" description="Name of the application being secured as defined in the backend security datastore."
        encrypted="false" />
      <add name="ConnectionString" value="" description="Connection string to be used for connection to the backend security datastore."
        encrypted="false" />
      <add name="ProviderType" value="GSF.Security.LdapSecurityProvider, GSF.Security"
        description="The type to be used for enforcing security." encrypted="false" />
      <add name="IncludedResources" value="Topic.Name=*;Queue.Name=*" description="Semicolon delimited list of resources to be secured along with role names."
        encrypted="false" />
      <add name="ExcludedResources" value="*/mex;*/Publish;*/GetClients;*/GetQueues;*/GetTopics;*/SecurityService.svc/*"
        description="Semicolon delimited list of resources to be excluded from being secured."
        encrypted="false" />
      <add name="NotificationSmtpServer" value="localhost" description="SMTP server to be used for sending out email notification messages."
        encrypted="false" />
      <add name="NotificationSenderEmail" value="sender@company.com" description="Email address of the sender of email notification messages." 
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
<a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br /><a href="T_GSF_ServiceBus_ServiceBusService">GSF.ServiceBus.ServiceBusService</a><br />