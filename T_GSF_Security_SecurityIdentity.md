# SecurityIdentity Class
 

A class that implements <a href="http://msdn2.microsoft.com/en-us/library/cfh703cy" target="_blank">IIdentity</a> interface to facilitate custom role-based security.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Security.SecurityIdentity<br />
**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class SecurityIdentity : <a href="http://msdn2.microsoft.com/en-us/library/cfh703cy" target="_blank">IIdentity</a>
```

**VB**<br />
``` VB
Public Class SecurityIdentity
	Implements <a href="http://msdn2.microsoft.com/en-us/library/cfh703cy" target="_blank">IIdentity</a>
```

**C++**<br />
``` C++
public ref class SecurityIdentity : <a href="http://msdn2.microsoft.com/en-us/library/cfh703cy" target="_blank">IIdentity</a>
```

**F#**<br />
``` F#
type SecurityIdentity =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/cfh703cy" target="_blank">IIdentity</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityIdentity = function();

Type.createClass(
	'GSF.Security.SecurityIdentity',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/cfh703cy" target="_blank">IIdentity</a>);
```

The SecurityIdentity type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_SecurityIdentity__ctor">SecurityIdentity</a></td><td>
Initializes a new instance of the SecurityIdentity class.</td></tr></table>&nbsp;
<a href="#securityidentity-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityIdentity_AuthenticationType">AuthenticationType</a></td><td>
Gets the type of authentication used to identify the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityIdentity_IsAuthenticated">IsAuthenticated</a></td><td>
Gets a boolean value that indicates whether the user has been authenticated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityIdentity_Name">Name</a></td><td>
Gets the user's login name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_SecurityIdentity_Provider">Provider</a></td><td>
Gets the <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> of the user.</td></tr></table>&nbsp;
<a href="#securityidentity-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#securityidentity-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#securityidentity-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Security">GSF.Security Namespace</a><br /><a href="T_GSF_Security_SecurityPrincipal">GSF.Security.SecurityPrincipal</a><br /><a href="T_GSF_Security_ISecurityProvider">GSF.Security.ISecurityProvider</a><br />