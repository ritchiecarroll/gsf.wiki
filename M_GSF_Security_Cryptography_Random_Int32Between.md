# Random.Int32Between Method 
 

Generates a cryptographically strong 32-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Int32Between(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startNumber,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> stopNumber
)
```

**VB**<br />
``` VB
Public Shared Function Int32Between ( 
	startNumber As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	stopNumber As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Int32Between(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startNumber, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> stopNumber
)
```

**F#**<br />
``` F#
static member Int32Between : 
        startNumber : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stopNumber : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Random.Int32Between = function(startNumber, stopNumber);
```


#### Parameters
&nbsp;<dl><dt>startNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> that is the low end of our range.</dd><dt>stopNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> that is the high end of our range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> that is generated between the *startNumber* and the *stopNumber*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/30ey6wfx" target="_blank">CryptographicException</a></td><td>The cryptographic service provider (CSP) cannot be acquired.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Random">Random Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />