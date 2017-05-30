# BitwiseCast.ToUInt24 Method 
 

Performs proper bitwise conversion between signed and unsigned value

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_UInt24">UInt24</a> ToUInt24(
	<a href="T_GSF_Int24">Int24</a> signedInt
)
```

**VB**<br />
``` VB
Public Shared Function ToUInt24 ( 
	signedInt As <a href="T_GSF_Int24">Int24</a>
) As <a href="T_GSF_UInt24">UInt24</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_UInt24">UInt24</a> ToUInt24(
	<a href="T_GSF_Int24">Int24</a> signedInt
)
```

**F#**<br />
``` F#
static member ToUInt24 : 
        signedInt : <a href="T_GSF_Int24">Int24</a> -> <a href="T_GSF_UInt24">UInt24</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitwiseCast.ToUInt24 = function(signedInt);
```


#### Parameters
&nbsp;<dl><dt>signedInt</dt><dd>Type: <a href="T_GSF_Int24">GSF.Int24</a><br />Signed integer that is passed in to be converted to an unsigned integer.</dd></dl>

#### Return Value
Type: <a href="T_GSF_UInt24">UInt24</a><br />The unsigned integer value.

## Remarks

This function is useful because CType(n, UInt24) will throw an OverflowException for values less than zero.

For example, this function correctly converts signed 24-bit integer -8388608 (i.e., Int24.MinValue) to unsigned 24-bit integer 8388608.


## See Also


#### Reference
<a href="T_GSF_BitwiseCast">BitwiseCast Class</a><br /><a href="N_GSF">GSF Namespace</a><br />