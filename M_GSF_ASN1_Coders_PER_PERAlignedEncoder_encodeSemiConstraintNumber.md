# PERAlignedEncoder.encodeSemiConstraintNumber Method 
 

Encoding of a semi-constrained whole number ITU-T X.691. 10.7. NOTE – (Tutorial) This procedure is used when a lower bound can be identified but not an upper bound. The encoding procedure places the offset from the lower bound into the minimum number of octets as a non-negative-binary-integer, and requires an explicit length encoding (typically a single octet) as specified in later procedures.

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeSemiConstraintNumber(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> val,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> min,
	<a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> stream
)
```

**VB**<br />
``` VB
Protected Overridable Function encodeSemiConstraintNumber ( 
	val As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	min As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	stream As <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeSemiConstraintNumber(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> val, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> min, 
	<a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a>^ stream
)
```

**F#**<br />
``` F#
abstract encodeSemiConstraintNumber : 
        val : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        min : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override encodeSemiConstraintNumber : 
        val : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        min : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function encodeSemiConstraintNumber(val, min, stream);
```


#### Parameters
&nbsp;<dl><dt>val</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="val"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeSemiConstraintNumber(System.Int32,System.Int32,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd><dt>min</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="min"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeSemiConstraintNumber(System.Int32,System.Int32,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd><dt>stream</dt><dd>Type: <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">GSF.ASN1.Utilities.BitArrayOutputStream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeSemiConstraintNumber(System.Int32,System.Int32,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeSemiConstraintNumber(System.Int32,System.Int32,GSF.ASN1.Utilities.BitArrayOutputStream)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />