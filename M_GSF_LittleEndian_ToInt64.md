# LittleEndian.ToInt64 Method (Byte)
 

Returns a 64-bit signed integer converted from eight bytes, accounting for target endian-order, at a specified position in a byte array.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> ToInt64(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>* buffer
)
```

**VB**<br />
``` VB

```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> ToInt64(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>* buffer
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>*<br />An array of bytes (i.e., buffer containing binary image of value).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />A 64-bit signed integer formed by eight bytes beginning at startIndex.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>value is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>startIndex is less than zero or greater than the length of value minus 1.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_LittleEndian">LittleEndian Class</a><br /><a href="Overload_GSF_LittleEndian_ToInt64">ToInt64 Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />