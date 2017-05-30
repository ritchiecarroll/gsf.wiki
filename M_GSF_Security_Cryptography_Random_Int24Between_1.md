# Random.Int24Between Method (UInt24, UInt24)
 

Generates a cryptographically strong unsigned 24-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_UInt24">UInt24</a> Int24Between(
	<a href="T_GSF_UInt24">UInt24</a> startNumber,
	<a href="T_GSF_UInt24">UInt24</a> stopNumber
)
```

**VB**<br />
``` VB
Public Shared Function Int24Between ( 
	startNumber As <a href="T_GSF_UInt24">UInt24</a>,
	stopNumber As <a href="T_GSF_UInt24">UInt24</a>
) As <a href="T_GSF_UInt24">UInt24</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_UInt24">UInt24</a> Int24Between(
	<a href="T_GSF_UInt24">UInt24</a> startNumber, 
	<a href="T_GSF_UInt24">UInt24</a> stopNumber
)
```

**F#**<br />
``` F#
static member Int24Between : 
        startNumber : <a href="T_GSF_UInt24">UInt24</a> * 
        stopNumber : <a href="T_GSF_UInt24">UInt24</a> -> <a href="T_GSF_UInt24">UInt24</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Random.Int24Between = function(startNumber, stopNumber);
```


#### Parameters
&nbsp;<dl><dt>startNumber</dt><dd>Type: <a href="T_GSF_UInt24">GSF.UInt24</a><br />A <a href="P_GSF_Security_Cryptography_Random_UInt24">UInt24</a> that is the low end of our range.</dd><dt>stopNumber</dt><dd>Type: <a href="T_GSF_UInt24">GSF.UInt24</a><br />A <a href="P_GSF_Security_Cryptography_Random_UInt24">UInt24</a> that is the high end of our range.</dd></dl>

#### Return Value
Type: <a href="T_GSF_UInt24">UInt24</a><br />A <a href="P_GSF_Security_Cryptography_Random_UInt24">UInt24</a> that is generated between the *startNumber* and the *stopNumber*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/30ey6wfx" target="_blank">CryptographicException</a></td><td>The cryptographic service provider (CSP) cannot be acquired.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Random">Random Class</a><br /><a href="Overload_GSF_Security_Cryptography_Random_Int24Between">Int24Between Overload</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />