# BitMath.CountTrailingZeros Method (UInt64)
 

Counts the number of consecutive 0's starting from the lowest bit working up.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CountTrailingZeros(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> value
)
```

**VB**<br />
``` VB
Public Shared Function CountTrailingZeros ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CountTrailingZeros(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> value
)
```

**F#**<br />
``` F#
static member CountTrailingZeros : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitMath.CountTrailingZeros = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />\[Missing <param name="value"/> documentation for "M:GSF.BitMath.CountTrailingZeros(System.UInt64)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.BitMath.CountTrailingZeros(System.UInt64)"\]

## Remarks
Unfortunately, c# cannot call the cpu instruction ctz Example from http://en.wikipedia.org/wiki/Find_first_set

## See Also


#### Reference
<a href="T_GSF_BitMath">BitMath Class</a><br /><a href="Overload_GSF_BitMath_CountTrailingZeros">CountTrailingZeros Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />