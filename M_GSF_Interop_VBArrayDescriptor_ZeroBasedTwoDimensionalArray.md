# VBArrayDescriptor.ZeroBasedTwoDimensionalArray Method 
 

Returns a <a href="T_GSF_Interop_VBArrayDescriptor">VBArrayDescriptor</a> object for a two dimensional array with zero-based index.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Interop_VBArrayDescriptor">VBArrayDescriptor</a> ZeroBasedTwoDimensionalArray(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dimensionOneLength,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dimensionTwoLength
)
```

**VB**<br />
``` VB
Public Shared Function ZeroBasedTwoDimensionalArray ( 
	dimensionOneLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	dimensionTwoLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Interop_VBArrayDescriptor">VBArrayDescriptor</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Interop_VBArrayDescriptor">VBArrayDescriptor</a>^ ZeroBasedTwoDimensionalArray(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dimensionOneLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dimensionTwoLength
)
```

**F#**<br />
``` F#
static member ZeroBasedTwoDimensionalArray : 
        dimensionOneLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        dimensionTwoLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Interop_VBArrayDescriptor">VBArrayDescriptor</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.VBArrayDescriptor.ZeroBasedTwoDimensionalArray = function(dimensionOneLength, dimensionTwoLength);
```


#### Parameters
&nbsp;<dl><dt>dimensionOneLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Length of array in dimension one.</dd><dt>dimensionTwoLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Length of array in dimension two.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Interop_VBArrayDescriptor">VBArrayDescriptor</a><br />A <a href="T_GSF_Interop_VBArrayDescriptor">VBArrayDescriptor</a> object.

## See Also


#### Reference
<a href="T_GSF_Interop_VBArrayDescriptor">VBArrayDescriptor Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />