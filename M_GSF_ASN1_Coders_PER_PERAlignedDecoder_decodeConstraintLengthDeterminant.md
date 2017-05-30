# PERAlignedDecoder.decodeConstraintLengthDeterminant Method 
 

Decode the constraint length determinant. ITU-T X.691. 10.9. General rules for encoding a length determinant

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> decodeConstraintLengthDeterminant(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> min,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> max,
	<a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> stream
)
```

**VB**<br />
``` VB
Protected Overridable Function decodeConstraintLengthDeterminant ( 
	min As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	max As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	stream As <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> decodeConstraintLengthDeterminant(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> min, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> max, 
	<a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a>^ stream
)
```

**F#**<br />
``` F#
abstract decodeConstraintLengthDeterminant : 
        min : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        max : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override decodeConstraintLengthDeterminant : 
        min : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        max : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function decodeConstraintLengthDeterminant(min, max, stream);
```


#### Parameters
&nbsp;<dl><dt>min</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="min"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeConstraintLengthDeterminant(System.Int32,System.Int32,GSF.ASN1.Utilities.BitArrayInputStream)"\]</dd><dt>max</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="max"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeConstraintLengthDeterminant(System.Int32,System.Int32,GSF.ASN1.Utilities.BitArrayInputStream)"\]</dd><dt>stream</dt><dd>Type: <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">GSF.ASN1.Utilities.BitArrayInputStream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeConstraintLengthDeterminant(System.Int32,System.Int32,GSF.ASN1.Utilities.BitArrayInputStream)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeConstraintLengthDeterminant(System.Int32,System.Int32,GSF.ASN1.Utilities.BitArrayInputStream)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />