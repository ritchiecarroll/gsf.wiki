# PERAlignedEncoder.encodeUnconstraintNumber Method 
 

Encoding of a unconstrained whole number ITU-T X.691. 10.8. NOTE – (Tutorial) This case only arises in the encoding of the value of an integer type with no lower bound. The procedure encodes the value as a 2's-complement-binary-integer into the minimum number of octets required to accommodate the encoding, and requires an explicit length encoding (typically a single octet) as specified in later procedures.

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeUnconstraintNumber(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> val,
	<a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> stream
)
```

**VB**<br />
``` VB
Protected Overridable Function encodeUnconstraintNumber ( 
	val As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	stream As <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeUnconstraintNumber(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> val, 
	<a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a>^ stream
)
```

**F#**<br />
``` F#
abstract encodeUnconstraintNumber : 
        val : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override encodeUnconstraintNumber : 
        val : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">BitArrayOutputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function encodeUnconstraintNumber(val, stream);
```


#### Parameters
&nbsp;<dl><dt>val</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />\[Missing <param name="val"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeUnconstraintNumber(System.Int64,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd><dt>stream</dt><dd>Type: <a href="T_GSF_ASN1_Utilities_BitArrayOutputStream">GSF.ASN1.Utilities.BitArrayOutputStream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeUnconstraintNumber(System.Int64,GSF.ASN1.Utilities.BitArrayOutputStream)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeUnconstraintNumber(System.Int64,GSF.ASN1.Utilities.BitArrayOutputStream)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />