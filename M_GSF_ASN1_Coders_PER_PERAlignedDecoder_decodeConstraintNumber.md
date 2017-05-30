# PERAlignedDecoder.decodeConstraintNumber Method 
 

Decode of the constrained whole number ITU-T X.691. 10.5. NOTE – (Tutorial) This subclause is referenced by other clauses, and itself references earlier clauses for the production of a nonnegative-binary-integer or a 2's-complement-binary-integer encoding.

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> decodeConstraintNumber(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> min,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> max,
	<a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> stream
)
```

**VB**<br />
``` VB
Protected Overridable Function decodeConstraintNumber ( 
	min As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	max As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	stream As <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> decodeConstraintNumber(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> min, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> max, 
	<a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a>^ stream
)
```

**F#**<br />
``` F#
abstract decodeConstraintNumber : 
        min : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        max : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 
override decodeConstraintNumber : 
        min : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        max : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 
```

**JavaScript**<br />
``` JavaScript
function decodeConstraintNumber(min, max, stream);
```


#### Parameters
&nbsp;<dl><dt>min</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />\[Missing <param name="min"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeConstraintNumber(System.Int64,System.Int64,GSF.ASN1.Utilities.BitArrayInputStream)"\]</dd><dt>max</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />\[Missing <param name="max"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeConstraintNumber(System.Int64,System.Int64,GSF.ASN1.Utilities.BitArrayInputStream)"\]</dd><dt>stream</dt><dd>Type: <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">GSF.ASN1.Utilities.BitArrayInputStream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeConstraintNumber(System.Int64,System.Int64,GSF.ASN1.Utilities.BitArrayInputStream)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeConstraintNumber(System.Int64,System.Int64,GSF.ASN1.Utilities.BitArrayInputStream)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />