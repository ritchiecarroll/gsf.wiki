# SecurityProviderBase.CanResetPassword Property 
 

Gets a boolean value that indicates whether <a href="M_GSF_Security_SecurityProviderBase_ResetPassword">ResetPassword(String)</a> operation is supported.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CanResetPassword { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property CanResetPassword As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CanResetPassword {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
abstract CanResetPassword : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override CanResetPassword : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_CanResetPassword();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_Security_ISecurityProvider_CanResetPassword">ISecurityProvider.CanResetPassword</a><br />

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />