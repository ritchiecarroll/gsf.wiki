# Random.Int64 Property 
 

Generates a cryptographically strong 64-bit random integer.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> Int64 { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property Int64 As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
	Get
```

**C++**<br />
``` C++
public:
static property <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> Int64 {
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> get ();
}
```

**F#**<br />
``` F#
static member Int64 : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Random.get_Int64 = function();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/30ey6wfx" target="_blank">CryptographicException</a></td><td>The cryptographic service provider (CSP) cannot be acquired.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Random">Random Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />