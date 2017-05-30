# UserAccountControl.IsUserAdmin Property 
 

Returns `true` if the current user has administrator privileges.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsUserAdmin { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property IsUserAdmin As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
static property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsUserAdmin {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
static member IsUserAdmin : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserAccountControl.get_IsUserAdmin = function();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
If UAC is on, then this property will return `true` even if the current process is not running elevated. If UAC is off, then this property will return `true` if the user is part of the built-in <i>Administrators</i> group.

## See Also


#### Reference
<a href="T_GSF_Identity_UserAccountControl">UserAccountControl Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />