# Random.GetBytes Method 
 

Fills an array of bytes with a cryptographically strong sequence of random values.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void GetBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer
)
```

**VB**<br />
``` VB
Public Shared Sub GetBytes ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
)
```

**C++**<br />
``` C++
public:
static void GetBytes(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer
)
```

**F#**<br />
``` F#
static member GetBytes : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Random.GetBytes = function(buffer);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The array to fill with a cryptographically strong sequence of random values.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/30ey6wfx" target="_blank">CryptographicException</a></td><td>The cryptographic service provider (CSP) cannot be acquired.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>buffer is null.</td></tr></table>

## Remarks

The length of the byte array determines how many cryptographically strong random bytes are produced.

This method is thread safe.


## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Random">Random Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />