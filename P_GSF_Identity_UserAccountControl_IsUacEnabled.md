# UserAccountControl.IsUacEnabled Property 
 

Returns `true` if User Account Control (UAC) is enabled on this machine.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsUacEnabled { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property IsUacEnabled As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
static property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsUacEnabled {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
static member IsUacEnabled : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserAccountControl.get_IsUacEnabled = function();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
This value is obtained by checking the LUA registry key. It is possible that the user has not restarted the machine after enabling/disabling UAC. In that case, the value of the registry key does not reflect the true state of affairs.

## See Also


#### Reference
<a href="T_GSF_Identity_UserAccountControl">UserAccountControl Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />