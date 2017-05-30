# EndianOrder.ToUInt24 Method 
 

Returns a 24-bit unsigned integer converted from three bytes, accounting for target endian-order, at a specified position in a byte array.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_UInt24">UInt24</a> ToUInt24(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] value,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
)
```

**VB**<br />
``` VB
Public Function ToUInt24 ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_UInt24">UInt24</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_UInt24">UInt24</a> ToUInt24(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ value, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
)
```

**F#**<br />
``` F#
member ToUInt24 : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_UInt24">UInt24</a> 

```

**JavaScript**<br />
``` JavaScript
function ToUInt24(value, startIndex);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />An array of bytes (i.e., buffer containing binary image of value).</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting position within value.</dd></dl>

#### Return Value
Type: <a href="T_GSF_UInt24">UInt24</a><br />A 24-bit unsigned integer formed by three bytes beginning at startIndex.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>value is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>startIndex is less than zero or greater than the length of value minus 1.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_EndianOrder">EndianOrder Class</a><br /><a href="N_GSF">GSF Namespace</a><br />