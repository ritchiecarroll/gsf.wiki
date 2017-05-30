# SecurityProviderCache Class
 

A helper class that manages the caching of <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>s.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Security.SecurityProviderCache<br />
**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class SecurityProviderCache
```

**VB**<br />
``` VB
Public NotInheritable Class SecurityProviderCache
```

**C++**<br />
``` C++
public ref class SecurityProviderCache abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type SecurityProviderCache =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityProviderCache = function();

Type.createClass(
	'GSF.Security.SecurityProviderCache');
```

The SecurityProviderCache type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_SecurityProviderCache_CurrentProvider">CurrentProvider</a></td><td>
Gets or sets the <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> of the current user.</td></tr></table>&nbsp;
<a href="#securityprovidercache-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_SecurityProviderCache_ReauthenticateCurrentPrincipal">ReauthenticateCurrentPrincipal</a></td><td>
Attempts to reauthenticate the current thread principal after their provider has been removed from the cache.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_SecurityProviderCache_TryGetCachedProvider">TryGetCachedProvider</a></td><td>
Attempts to get cached <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> for the given *username*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_SecurityProviderCache_ValidateCurrentProvider">ValidateCurrentProvider</a></td><td>
Validates that current provider is ready, creating it if necessary.</td></tr></table>&nbsp;
<a href="#securityprovidercache-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Security">GSF.Security Namespace</a><br />