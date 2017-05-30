# AuthorizeControllerRoleAttribute Class
 

Defines an MVC filter attribute to handle the GSF role based security model.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/dd493051" target="_blank">FilterAttribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Security.AuthorizeControllerRoleAttribute<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Class|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Method, Inherited = false)]
public class AuthorizeControllerRoleAttribute : <a href="http://msdn2.microsoft.com/en-us/library/dd493051" target="_blank">FilterAttribute</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/dd492272" target="_blank">IAuthorizationFilter</a>, <a href="http://msdn2.microsoft.com/en-us/library/dd470347" target="_blank">IExceptionFilter</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Class Or <a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Method, Inherited := false)>
Public Class AuthorizeControllerRoleAttribute
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/dd493051" target="_blank">FilterAttribute</a>
	Implements <a href="http://msdn2.microsoft.com/en-us/library/dd492272" target="_blank">IAuthorizationFilter</a>, <a href="http://msdn2.microsoft.com/en-us/library/dd470347" target="_blank">IExceptionFilter</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Class|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Method, Inherited = false)]
public ref class AuthorizeControllerRoleAttribute : public <a href="http://msdn2.microsoft.com/en-us/library/dd493051" target="_blank">FilterAttribute</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/dd492272" target="_blank">IAuthorizationFilter</a>, <a href="http://msdn2.microsoft.com/en-us/library/dd470347" target="_blank">IExceptionFilter</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Class|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Method, Inherited = false)>]
type AuthorizeControllerRoleAttribute =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/dd493051" target="_blank">FilterAttribute</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/dd492272" target="_blank">IAuthorizationFilter</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/dd470347" target="_blank">IExceptionFilter</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Security.AuthorizeControllerRoleAttribute = function();

Type.createClass(
	'GSF.Web.Security.AuthorizeControllerRoleAttribute',
	<a href="http://msdn2.microsoft.com/en-us/library/dd493051" target="_blank">FilterAttribute</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/dd492272" target="_blank">IAuthorizationFilter</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/dd470347" target="_blank">IExceptionFilter</a>);
```

The AuthorizeControllerRoleAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_AuthorizeControllerRoleAttribute__ctor">AuthorizeControllerRoleAttribute()</a></td><td>
Creates a new MVC based authorization attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_AuthorizeControllerRoleAttribute__ctor_1">AuthorizeControllerRoleAttribute(String)</a></td><td>
Creates a new MVC based authorization attribute for specified roles.</td></tr></table>&nbsp;
<a href="#authorizecontrollerroleattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/gg402090" target="_blank">AllowMultiple</a></td><td>
Gets or sets a value that indicates whether more than one instance of the filter attribute can be specified.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dd493051" target="_blank">FilterAttribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd492686" target="_blank">Order</a></td><td>
Gets or sets the order in which the action filters are executed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dd493051" target="_blank">FilterAttribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Security_AuthorizeControllerRoleAttribute_SecurityExceptionViewName">SecurityExceptionViewName</a></td><td>
Gets or sets view name to show for security exceptions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Security_AuthorizeControllerRoleAttribute_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets settings category to use for loading data context for security info.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sa1bf03e" target="_blank">TypeId</a></td><td>
When implemented in a derived class, gets a unique identifier for this <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr></table>&nbsp;
<a href="#authorizecontrollerroleattribute-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/09ds241w" target="_blank">Equals</a></td><td>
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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_AuthorizeControllerRoleAttribute_OnAuthorization">OnAuthorization</a></td><td>
Called when authorization is required.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_AuthorizeControllerRoleAttribute_OnException">OnException</a></td><td>
Called when an exception occurs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#authorizecontrollerroleattribute-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Web_Security_AuthorizeControllerRoleAttribute_AllowedRoles">AllowedRoles</a></td><td>
Gets allowed roles as a string array.</td></tr></table>&nbsp;
<a href="#authorizecontrollerroleattribute-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#authorizecontrollerroleattribute-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />