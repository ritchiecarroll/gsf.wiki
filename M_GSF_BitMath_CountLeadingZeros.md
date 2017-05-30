# BitMath.CountLeadingZeros Method (UInt32)
 

Counts the number of consecutive 0's starting from the highest bit working down.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CountLeadingZeros(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> value
)
```

**VB**<br />
``` VB
Public Shared Function CountLeadingZeros ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CountLeadingZeros(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> value
)
```

**F#**<br />
``` F#
static member CountLeadingZeros : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitMath.CountLeadingZeros = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="value"/> documentation for "M:GSF.BitMath.CountLeadingZeros(System.UInt32)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.BitMath.CountLeadingZeros(System.UInt32)"\]

## Remarks
Unfortunately, c# cannot call the cpu instruction clz Example from http://en.wikipedia.org/wiki/Find_first_set

## See Also


#### Reference
<a href="T_GSF_BitMath">BitMath Class</a><br /><a href="Overload_GSF_BitMath_CountLeadingZeros">CountLeadingZeros Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />