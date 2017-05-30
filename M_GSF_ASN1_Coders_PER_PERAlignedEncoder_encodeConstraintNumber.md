# PERAlignedEncoder.encodeConstraintNumber Method 
 

Encoding of a constrained whole number ITU-T X.691. 10.5. NOTE – (Tutorial) This subclause is referenced by other clauses, and itself references earlier clauses for the production of a nonnegative-binary-integer or a 2's-complement-binary-integer encoding.

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeConstraintNumber(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> val,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> min,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> max,
	<a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> stream
)
```

**VB**<br />
``` VB
Protected Overridable Function encodeConstraintNumber ( 
	val As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	min As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	max As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	stream As <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeConstraintNumber(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> val, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> min, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> max, 
	<a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a>^ stream
)
```

**F#**<br />
``` F#
abstract encodeConstraintNumber : 
        val : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        min : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        max : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override encodeConstraintNumber : 
        val : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        min : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        max : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function encodeConstraintNumber(val, min, max, stream);
```


#### Parameters
&nbsp;<dl><dt>val</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />\[Missing <param name="val"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeConstraintNumber(System.Int64,System.Int64,System.Int64,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd><dt>min</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />\[Missing <param name="min"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeConstraintNumber(System.Int64,System.Int64,System.Int64,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd><dt>max</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />\[Missing <param name="max"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeConstraintNumber(System.Int64,System.Int64,System.Int64,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd><dt>stream</dt><dd>Type: <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">GSF.ASN1.Utilities.BitArrayOutputStream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeConstraintNumber(System.Int64,System.Int64,System.Int64,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeConstraintNumber(System.Int64,System.Int64,System.Int64,GSF.ASN1.Utilities.BitArrayOutputStream)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />