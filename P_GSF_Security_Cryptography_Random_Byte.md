# Random.Byte Property 
 

Generates a cryptographically strong 8-bit random integer.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> Byte { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property Byte As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>
	Get
```

**C++**<br />
``` C++
public:
static property <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> Byte {
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> get ();
}
```

**F#**<br />
``` F#
static member Byte : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> with get

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Random.get_Byte = function();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/30ey6wfx" target="_blank">CryptographicException</a></td><td>The cryptographic service provider (CSP) cannot be acquired.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Random">Random Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />