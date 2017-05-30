# EndianOrder.GetBytes Method (Int16)
 

Returns the specified 16-bit signed integer value as an array of bytes.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] GetBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value
)
```

**VB**<br />
``` VB
Public Function GetBytes ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ GetBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value
)
```

**F#**<br />
``` F#
member GetBytes : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript
function GetBytes(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />The number to convert.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />An array of bytes with length 2.

## See Also


#### Reference
<a href="T_GSF_EndianOrder">EndianOrder Class</a><br /><a href="Overload_GSF_EndianOrder_GetBytes">GetBytes Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />