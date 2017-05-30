# PERAlignedDecoder.decodeUnconstraintNumber Method 
 

Decode the unconstrained whole number ITU-T X.691. 10.8. NOTE – (Tutorial) This case only arises in the encoding of the value of an integer type with no lower bound. The procedure encodes the value as a 2's-complement-binary-integer into the minimum number of octets required to accommodate the encoding, and requires an explicit length encoding (typically a single octet) as specified in later procedures.

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> decodeUnconstraintNumber(
	<a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> stream
)
```

**VB**<br />
``` VB
Protected Overridable Function decodeUnconstraintNumber ( 
	stream As <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> decodeUnconstraintNumber(
	<a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a>^ stream
)
```

**F#**<br />
``` F#
abstract decodeUnconstraintNumber : 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override decodeUnconstraintNumber : 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function decodeUnconstraintNumber(stream);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">GSF.ASN1.Utilities.BitArrayInputStream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeUnconstraintNumber(GSF.ASN1.Utilities.BitArrayInputStream)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeUnconstraintNumber(GSF.ASN1.Utilities.BitArrayInputStream)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />