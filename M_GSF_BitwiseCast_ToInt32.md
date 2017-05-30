# BitwiseCast.ToInt32 Method 
 

Performs proper bitwise conversion between unsigned and signed value

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ToInt32(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> unsignedInt
)
```

**VB**<br />
``` VB
Public Shared Function ToInt32 ( 
	unsignedInt As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ToInt32(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> unsignedInt
)
```

**F#**<br />
``` F#
static member ToInt32 : 
        unsignedInt : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitwiseCast.ToInt32 = function(unsignedInt);
```


#### Parameters
&nbsp;<dl><dt>unsignedInt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Unsigned integer that is passed in to be converted to a signed Int32.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The int value.

## Remarks

This function is useful because Convert.ToInt32 will throw an OverflowException for values greater than Int32.MaxValue.

For example, this function correctly converts unsigned 32-bit integer 4294967295 (i.e., UInt32.MaxValue) to signed 32-bit integer -1.


## See Also


#### Reference
<a href="T_GSF_BitwiseCast">BitwiseCast Class</a><br /><a href="N_GSF">GSF Namespace</a><br />