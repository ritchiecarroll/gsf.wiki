# UserInfo.Exists Property 
 

Gets flag that determines if user exists.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Exists { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Exists As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Exists {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
member Exists : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_Exists();

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if user is found to exist; otherwise `false`.

## Remarks

Unlike other properties in this class, Exists will still work even if the domain server is unavailable. Calling this property without access to a domain server will return `true` if the user is authenticated. This only succeeds if the current user is the same as the <a href="P_GSF_Identity_UserInfo_LoginID">LoginID</a>, there is no way to determine if a user other than the currently authenticated user exists without access to the domain server. Local accounts are not subject to these constraints since the domain server will effectively be your local computer which is always accessible.

Since this property can check the <a href="http://msdn2.microsoft.com/en-us/library/sh5x3s59" target="_blank">WindowsPrincipal</a> to determine if the current thread identity is authenticated, it is important that consumers add the following code at application startup: 
```
AppDomain.CurrentDomain.SetPrincipalPolicy(PrincipalPolicy.WindowsPrincipal);
```


If a laptop user that's normally connected to the domain takes their computer on the road without VPN or other connectivity to the domain, the user can still login to the laptop using cached credentials therefore they are still considered to exist. Without access to the domain, no user information will be available (such as the <a href="P_GSF_Identity_UserInfo_Groups">Groups</a> listing) - if this data is needed offline it will need to be cached by the application in anticipation of offline access.


## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />