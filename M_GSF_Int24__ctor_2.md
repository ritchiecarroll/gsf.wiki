# Int24 Constructor (Int32)
 

Creates 24-bit signed integer from a 32-bit signed integer.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Int24(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value
)
```

**VB**<br />
``` VB
Public Sub New ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
Int24(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value
)
```

**F#**<br />
``` F#
new : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> Int24
```

**JavaScript**<br />
``` JavaScript
GSF.Int24 = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />32-bit signed integer to use as new 24-bit signed integer value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/41ktf3wy" target="_blank">OverflowException</a></td><td>Source values outside 24-bit min/max range will cause an overflow exception.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Int24">Int24 Structure</a><br /><a href="Overload_GSF_Int24__ctor">Int24 Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />