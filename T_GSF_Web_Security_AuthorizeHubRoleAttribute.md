# AuthorizeHubRoleAttribute Class
 

Defines a SignalR authorization attribute to handle the GSF role based security model.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Security.AuthorizeHubRoleAttribute<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Class|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Method, Inherited = false)]
public class AuthorizeHubRoleAttribute : <a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Class Or <a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Method, Inherited := false)>
Public Class AuthorizeHubRoleAttribute
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Class|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Method, Inherited = false)]
public ref class AuthorizeHubRoleAttribute : public <a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Class|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Method, Inherited = false)>]
type AuthorizeHubRoleAttribute =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Security.AuthorizeHubRoleAttribute = function();

Type.createClass(
	'GSF.Web.Security.AuthorizeHubRoleAttribute',
	<a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">Microsoft.AspNet.SignalR.AuthorizeAttribute</a>);
```

The AuthorizeHubRoleAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_AuthorizeHubRoleAttribute__ctor">AuthorizeHubRoleAttribute()</a></td><td>
Creates a new AuthorizeHubRoleAttribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_AuthorizeHubRoleAttribute__ctor_1">AuthorizeHubRoleAttribute(String)</a></td><td>
Creates a new AuthorizeHubRoleAttribute with specified allowed roles.</td></tr></table>&nbsp;
<a href="#authorizehubroleattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Security_AuthorizeHubRoleAttribute_AllowedRoles">AllowedRoles</a></td><td>
Gets the allowed <a href="http://msdn2.microsoft.com/en-us/library/jj908474" target="_blank">Roles()</a> as a string array.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908480" target="_blank">RequireOutgoing</a></td><td>
Set to false to apply authorization only to the invocations of any of the Hub's server-side methods. This property only affects attributes applied to the Hub class. This property cannot be read.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908474" target="_blank">Roles</a></td><td>
Gets or sets the user roles.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Security_AuthorizeHubRoleAttribute_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets settings category to use for loading data context for security info.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sa1bf03e" target="_blank">TypeId</a></td><td>
When implemented in a derived class, gets a unique identifier for this <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908475" target="_blank">Users</a></td><td>
Gets or sets the authorized users.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a>.)</td></tr></table>&nbsp;
<a href="#authorizehubroleattribute-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908252" target="_blank">AuthorizeHubConnection</a></td><td>
Determines whether client is authorized to connect to <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908257" target="_blank">AuthorizeHubMethodInvocation</a></td><td>
Determines whether client is authorized to invoke the <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/09ds241w" target="_blank">Equals</a></td><td>
Returns a value that indicates whether this instance is equal to a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/365e1bxs" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tbkb5x6t" target="_blank">IsDefaultAttribute</a></td><td>
When overridden in a derived class, indicates whether the value of this instance is the default value for the derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wy7chz44" target="_blank">Match</a></td><td>
When overridden in a derived class, returns a value that indicates whether this instance equals a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Security_AuthorizeHubRoleAttribute_UserAuthorized">UserAuthorized</a></td><td>
Provides an entry point for custom authorization checks.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/jj908268" target="_blank">AuthorizeAttribute.UserAuthorized(IPrincipal)</a>.)</td></tr></table>&nbsp;
<a href="#authorizehubroleattribute-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj918502" target="_blank">_requireOutgoing</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890845" target="_blank">AuthorizeAttribute</a>.)</td></tr></table>&nbsp;
<a href="#authorizehubroleattribute-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#authorizehubroleattribute-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />