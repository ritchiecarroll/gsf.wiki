# LittleEndian.GetBytes(*T*) Method (*T*)
 

Returns the specified value as an array of bytes in the target endian-order.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] GetBytes<T>(
	T value
)
where T : struct, new(), <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>

```

**VB**<br />
``` VB
Public Shared Function GetBytes(Of T As {Structure, New, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>}) ( 
	value As T
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
generic<typename T>
where T : value class, gcnew(), <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>
static array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ GetBytes(
	T value
)
```

**F#**<br />
``` F#
static member GetBytes : 
        value : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[]  when 'T : struct, new() and <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />The value to convert.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Native value type to get bytes for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />An array of bytes with length 1.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*value* type is not primitive.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Cannot get bytes for *value* type.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_LittleEndian">LittleEndian Class</a><br /><a href="Overload_GSF_LittleEndian_GetBytes">GetBytes Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />