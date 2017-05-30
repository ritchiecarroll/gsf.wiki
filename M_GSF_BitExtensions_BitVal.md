# BitExtensions.BitVal Method 
 

Gets the bit value for the specified bit index (0 - 63).

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Bits">Bits</a> BitVal(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> bit
)
```

**VB**<br />
``` VB
Public Shared Function BitVal ( 
	bit As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Bits">Bits</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Bits">Bits</a> BitVal(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> bit
)
```

**F#**<br />
``` F#
static member BitVal : 
        bit : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Bits">Bits</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitExtensions.BitVal = function(bit);
```


#### Parameters
&nbsp;<dl><dt>bit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Bit index (0 - 63)</dd></dl>

#### Return Value
Type: <a href="T_GSF_Bits">Bits</a><br />Value of the specified *bit*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Parameter must be between 0 and 63.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_BitExtensions">BitExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />