# Random.Int64Between Method 
 

Generates a cryptographically strong 64-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> Int64Between(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> startNumber,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> stopNumber
)
```

**VB**<br />
``` VB
Public Shared Function Int64Between ( 
	startNumber As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	stopNumber As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> Int64Between(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> startNumber, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> stopNumber
)
```

**F#**<br />
``` F#
static member Int64Between : 
        startNumber : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        stopNumber : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Random.Int64Between = function(startNumber, stopNumber);
```


#### Parameters
&nbsp;<dl><dt>startNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> that is the low end of our range.</dd><dt>stopNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> that is the high end of our range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> that is generated between the *startNumber* and the *stopNumber*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/30ey6wfx" target="_blank">CryptographicException</a></td><td>The cryptographic service provider (CSP) cannot be acquired.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Random">Random Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />