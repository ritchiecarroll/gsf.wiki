# LittleEndian.GetBytes Method (Decimal)
 

Returns the specified 128-bit decimal value as an array of bytes.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] GetBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> value
)
```

**VB**<br />
``` VB
Public Shared Function GetBytes ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ GetBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a> value
)
```

**F#**<br />
``` F#
static member GetBytes : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.LittleEndian.GetBytes = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">System.Decimal</a><br />The number to convert.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />An array of bytes with length 16.

## See Also


#### Reference
<a href="T_GSF_LittleEndian">LittleEndian Class</a><br /><a href="Overload_GSF_LittleEndian_GetBytes">GetBytes Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />