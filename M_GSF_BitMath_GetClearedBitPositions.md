# BitMath.GetClearedBitPositions Method (UInt32)
 

Returns the bit position for every bit that is cleared in the provided value. Bit positions are defined as 0-31;

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> GetClearedBitPositions(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> value
)
```

**VB**<br />
``` VB
Public Shared Function GetClearedBitPositions ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ GetClearedBitPositions(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> value
)
```

**F#**<br />
``` F#
static member GetClearedBitPositions : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitMath.GetClearedBitPositions = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="value"/> documentation for "M:GSF.BitMath.GetClearedBitPositions(System.UInt32)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />\[Missing <returns> documentation for "M:GSF.BitMath.GetClearedBitPositions(System.UInt32)"\]

## See Also


#### Reference
<a href="T_GSF_BitMath">BitMath Class</a><br /><a href="Overload_GSF_BitMath_GetClearedBitPositions">GetClearedBitPositions Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />