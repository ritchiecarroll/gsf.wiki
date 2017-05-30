# Random.Int16Between Method 
 

Generates a cryptographically strong 16-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> Int16Between(
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> startNumber,
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> stopNumber
)
```

**VB**<br />
``` VB
Public Shared Function Int16Between ( 
	startNumber As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>,
	stopNumber As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> Int16Between(
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> startNumber, 
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> stopNumber
)
```

**F#**<br />
``` F#
static member Int16Between : 
        startNumber : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> * 
        stopNumber : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Random.Int16Between = function(startNumber, stopNumber);
```


#### Parameters
&nbsp;<dl><dt>startNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a> that is the low end of our range.</dd><dt>stopNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a> that is the high end of our range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a> that is generated between the *startNumber* and the *stopNumber*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/30ey6wfx" target="_blank">CryptographicException</a></td><td>The cryptographic service provider (CSP) cannot be acquired.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Random">Random Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />