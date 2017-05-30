# PERAlignedDecoder.decodeNormallySmallNumber Method 
 

Decode the normally small number ITU-T X.691. 10.6 NOTE – (Tutorial) This procedure is used when encoding a non-negative whole number that is expected to be small, but whose size is potentially unlimited due to the presence of an extension marker. An example is a choice index.

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> decodeNormallySmallNumber(
	<a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> stream
)
```

**VB**<br />
``` VB
Protected Overridable Function decodeNormallySmallNumber ( 
	stream As <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> decodeNormallySmallNumber(
	<a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a>^ stream
)
```

**F#**<br />
``` F#
abstract decodeNormallySmallNumber : 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override decodeNormallySmallNumber : 
        stream : <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">BitArrayInputStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function decodeNormallySmallNumber(stream);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="T_GSF_ASN1_Utilities_BitArrayInputStream">GSF.ASN1.Utilities.BitArrayInputStream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeNormallySmallNumber(GSF.ASN1.Utilities.BitArrayInputStream)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedDecoder.decodeNormallySmallNumber(GSF.ASN1.Utilities.BitArrayInputStream)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />