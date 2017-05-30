# UserAccountControl.IsCurrentProcessElevated Property 
 

Returns `true` if the current process is elevated, i.e. if the process went through an elevation consent phase.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsCurrentProcessElevated { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property IsCurrentProcessElevated As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
static property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsCurrentProcessElevated {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
static member IsCurrentProcessElevated : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserAccountControl.get_IsCurrentProcessElevated = function();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
This property will return `false` if UAC is disabled and the process is running as admin. It only determines whether the process went through the elevation procedure.

## See Also


#### Reference
<a href="T_GSF_Identity_UserAccountControl">UserAccountControl Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />