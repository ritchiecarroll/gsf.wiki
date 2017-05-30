# LittleEndian.ToDecimal Method (Byte[], Int32)
 

Returns a 128-bit decimal converted from 16 bytes, accounting for target endian-order, at a specified position in a byte array.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> ToDecimal(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
)
```

**VB**<br />
``` VB
Public Shared Function ToDecimal ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a> ToDecimal(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
)
```

**F#**<br />
``` F#
static member ToDecimal : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.LittleEndian.ToDecimal = function(buffer, startIndex);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />An array of bytes (i.e., buffer containing binary image of value).</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting position within value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a><br />A 128-bit decimal formed by 16 bytes beginning at startIndex.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>value is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>startIndex is less than zero or greater than the length of value minus 1.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_LittleEndian">LittleEndian Class</a><br /><a href="Overload_GSF_LittleEndian_ToDecimal">ToDecimal Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />