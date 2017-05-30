# BitwiseCast.ToUInt32 Method 
 

Performs proper bitwise conversion between signed and unsigned value

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> ToUInt32(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> signedInt
)
```

**VB**<br />
``` VB
Public Shared Function ToUInt32 ( 
	signedInt As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> ToUInt32(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> signedInt
)
```

**F#**<br />
``` F#
static member ToUInt32 : 
        signedInt : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitwiseCast.ToUInt32 = function(signedInt);
```


#### Parameters
&nbsp;<dl><dt>signedInt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Signed integer that is passed in to be converted to an unsigned integer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />The unsigned integer value.

## Remarks

This function is useful because Convert.ToUInt32 will throw an OverflowException for values less than zero.

For example, this function correctly converts signed 32-bit integer -2147483648 (i.e., Int32.MinValue) to unsigned 32-bit integer 2147483648.


## See Also


#### Reference
<a href="T_GSF_BitwiseCast">BitwiseCast Class</a><br /><a href="N_GSF">GSF Namespace</a><br />