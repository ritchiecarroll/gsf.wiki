# AuthorizeHubRoleAttribute.UserAuthorized Method 
 

Provides an entry point for custom authorization checks.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UserAuthorized(
	<a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a> user
)
```

**VB**<br />
``` VB
Protected Overrides Function UserAuthorized ( 
	user As <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UserAuthorized(
	<a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a>^ user
) override
```

**F#**<br />
``` F#
abstract UserAuthorized : 
        user : <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override UserAuthorized : 
        user : <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function UserAuthorized(user);
```


#### Parameters
&nbsp;<dl><dt>user</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">System.Security.Principal.IPrincipal</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a> for the client being authorize</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the user is authorized, otherwise, `false`.

## See Also


#### Reference
<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />