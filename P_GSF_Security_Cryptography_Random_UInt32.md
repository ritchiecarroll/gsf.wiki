# Random.UInt32 Property 
 

Generates a cryptographically strong unsigned 32-bit random integer.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> UInt32 { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property UInt32 As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
	Get
```

**C++**<br />
``` C++
public:
static property <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> UInt32 {
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> get ();
}
```

**F#**<br />
``` F#
static member UInt32 : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> with get

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Random.get_UInt32 = function();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/30ey6wfx" target="_blank">CryptographicException</a></td><td>The cryptographic service provider (CSP) cannot be acquired.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Random">Random Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />