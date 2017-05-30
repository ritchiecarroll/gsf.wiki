# BitwiseCast.ToInt24 Method 
 

Performs proper bitwise conversion between unsigned and signed value

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Int24">Int24</a> ToInt24(
	<a href="T_GSF_UInt24">UInt24</a> unsignedInt
)
```

**VB**<br />
``` VB
Public Shared Function ToInt24 ( 
	unsignedInt As <a href="T_GSF_UInt24">UInt24</a>
) As <a href="T_GSF_Int24">Int24</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Int24">Int24</a> ToInt24(
	<a href="T_GSF_UInt24">UInt24</a> unsignedInt
)
```

**F#**<br />
``` F#
static member ToInt24 : 
        unsignedInt : <a href="T_GSF_UInt24">UInt24</a> -> <a href="T_GSF_Int24">Int24</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitwiseCast.ToInt24 = function(unsignedInt);
```


#### Parameters
&nbsp;<dl><dt>unsignedInt</dt><dd>Type: <a href="T_GSF_UInt24">GSF.UInt24</a><br />Unsigned UInt24 that is passed in to be converted to a signed Int24.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Int24">Int24</a><br />The Int24 value.

## Remarks

This function is useful because CType(n, Int24) will throw an OverflowException for values greater than Int24.MaxValue.

For example, this function correctly converts unsigned 24-bit integer 16777215 (i.e., UInt24.MaxValue) to signed 24-bit integer -1.


## See Also


#### Reference
<a href="T_GSF_BitwiseCast">BitwiseCast Class</a><br /><a href="N_GSF">GSF Namespace</a><br />