# BitMath.IsPowerOfTwo Method (Int64)
 

Determines if the number is a power of 2.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsPowerOfTwo(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> value
)
```

**VB**<br />
``` VB
Public Shared Function IsPowerOfTwo ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsPowerOfTwo(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> value
)
```

**F#**<br />
``` F#
static member IsPowerOfTwo : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitMath.IsPowerOfTwo = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The value to check power of two properties</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.BitMath.IsPowerOfTwo(System.Int64)"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>If  is less than zero</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_BitMath">BitMath Class</a><br /><a href="Overload_GSF_BitMath_IsPowerOfTwo">IsPowerOfTwo Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />