# PERAlignedEncoder.encodeLengthDeterminant Method 
 

Encoding length determinant procedure. ITU-T X.691. 10.9. General rules for encoding a length determinant

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeLengthDeterminant(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length,
	<a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> stream
)
```

**VB**<br />
``` VB
Protected Overridable Function encodeLengthDeterminant ( 
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	stream As <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeLengthDeterminant(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length, 
	<a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a>^ stream
)
```

**F#**<br />
``` F#
abstract encodeLengthDeterminant : 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override encodeLengthDeterminant : 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function encodeLengthDeterminant(length, stream);
```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="length"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeLengthDeterminant(System.Int32,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd><dt>stream</dt><dd>Type: <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">GSF.ASN1.Utilities.BitArrayOutputStream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeLengthDeterminant(System.Int32,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeLengthDeterminant(System.Int32,GSF.ASN1.Utilities.BitArrayOutputStream)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />