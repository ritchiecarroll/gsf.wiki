# PERAlignedDecoder.decodeSemiConstraintNumber Method 
 

Decode the semi-constrained whole number ITU-T X.691. 10.7. NOTE – (Tutorial) This procedure is used when a lower bound can be identified but not an upper bound. The encoding procedure places the offset from the lower bound into the minimum number of octets as a non-negative-binary-integer, and requires an explicit length encoding (typically a single octet) as specified in later procedures.

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> decodeSemiConstraintNumber(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> min,
	<a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> stream
)
```

**VB**<br />
``` VB
Protected Overridable Function decodeSemiConstraintNumber ( 
	min As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	stream As <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> decodeSemiConstraintNumber(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> min, 
	<a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a>^ stream
)
```

**F#**<br />
``` F#
abstract decodeSemiConstraintNumber : 
        min : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override decodeSemiConstraintNumber : 
        min : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function decodeSemiConstraintNumber(min, stream);
```


#### Parameters
&nbsp;<dl><dt>min</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="min"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeSemiConstraintNumber(System.Int32,GSF.ASN1.Utilities.BitArrayInputStream)"\]</dd><dt>stream</dt><dd>Type: <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">GSF.ASN1.Utilities.BitArrayInputStream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeSemiConstraintNumber(System.Int32,GSF.ASN1.Utilities.BitArrayInputStream)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeSemiConstraintNumber(System.Int32,GSF.ASN1.Utilities.BitArrayInputStream)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />