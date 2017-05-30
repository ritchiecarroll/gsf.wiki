# UserAccountControl.IsCurrentProcessVirtualized Property 
 

Returns `true` if the current process is using UAC virtualization.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsCurrentProcessVirtualized { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property IsCurrentProcessVirtualized As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
static property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsCurrentProcessVirtualized {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
static member IsCurrentProcessVirtualized : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserAccountControl.get_IsCurrentProcessVirtualized = function();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
Under UAC virtualization, file system and registry accesses to specific locations performed by an application are redirected to provide backwards compatibility. 64-bit applications or applications that have an associated manifest do not enjoy UAC virtualization because they are assumed to be compatible with Vista and UAC.

## See Also


#### Reference
<a href="T_GSF_Identity_UserAccountControl">UserAccountControl Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />