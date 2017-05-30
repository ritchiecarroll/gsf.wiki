# BitMath.RoundUpToNearestPowerOfTwo Method (UInt32)
 

Rounds a number up to the nearest power of 2. If the value is a power of two, the same value is returned. If the value is larger than the largest power of 2. It is rounded down.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> RoundUpToNearestPowerOfTwo(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> value
)
```

**VB**<br />
``` VB
Public Shared Function RoundUpToNearestPowerOfTwo ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> RoundUpToNearestPowerOfTwo(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> value
)
```

**F#**<br />
``` F#
static member RoundUpToNearestPowerOfTwo : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitMath.RoundUpToNearestPowerOfTwo = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="value"/> documentation for "M:GSF.BitMath.RoundUpToNearestPowerOfTwo(System.UInt32)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />\[Missing <returns> documentation for "M:GSF.BitMath.RoundUpToNearestPowerOfTwo(System.UInt32)"\]

## Remarks
Method based on a method found at: http://graphics.stanford.edu/~seander/bithacks.htm Subtitle: Round up to the next highest power of 2

## See Also


#### Reference
<a href="T_GSF_BitMath">BitMath Class</a><br /><a href="Overload_GSF_BitMath_RoundUpToNearestPowerOfTwo">RoundUpToNearestPowerOfTwo Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />