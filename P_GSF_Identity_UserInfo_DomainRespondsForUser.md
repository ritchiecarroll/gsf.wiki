# UserInfo.DomainRespondsForUser Property 
 

Gets flag that determines if domain is responding to user existence.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> DomainRespondsForUser { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property DomainRespondsForUser As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> DomainRespondsForUser {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
member DomainRespondsForUser : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_DomainRespondsForUser();

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if domain responds and user exists; otherwise `false`.

## Remarks
Note that when the domain is unavailable, this function will return `false`.

## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />