# PERAlignedEncoder.encodeChoice Method 
 

Encoding of the choice structure ITU-T X.691. 22. NOTE – (Tutorial) A choice type is encoded by encoding an index specifying the chosen alternative. This is encoded as for a constrained integer (unless the extension marker is present in the choice type, in which case it is a normally small non-negative whole number) and would therefore typically occupy a fixed length bit-field of the minimum number of bits needed to encode the index. (Although it could in principle be arbitrarily large.) This is followed by the encoding of the chosen alternative, with alternatives that are extension additions encoded as if they were the value of an open type field. Where the choice has only one alternative, there is no encoding for the index.

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeChoice(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> obj,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream,
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> elementInfo
)
```

**VB**<br />
``` VB
Public Overrides Function encodeChoice ( 
	obj As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	elementInfo As <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeChoice(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ obj, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream, 
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>^ elementInfo
) override
```

**F#**<br />
``` F#
abstract encodeChoice : 
        obj : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override encodeChoice : 
        obj : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function encodeChoice(obj, stream, elementInfo);
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />\[Missing <param name="obj"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeChoice(System.Object,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeChoice(System.Object,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>elementInfo</dt><dd>Type: <a href="T_GSF_ASN1_Coders_ElementInfo">GSF.ASN1.Coders.ElementInfo</a><br />\[Missing <param name="elementInfo"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeChoice(System.Object,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeChoice(System.Object,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]

#### Implements
<a href="M_GSF_ASN1_Coders_IASN1TypesEncoder_encodeChoice">IASN1TypesEncoder.encodeChoice(Object, Stream, ElementInfo)</a><br />

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />