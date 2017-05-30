# BEREncoder.encodeHeader Method 
 

\[Missing <summary> documentation for "M:GSF.ASN1.Coders.BER.BEREncoder.encodeHeader(GSF.ASN1.Coders.DecodedObject{System.Int32},System.Int32,System.IO.Stream)"\]

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_BER">GSF.ASN1.Coders.BER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeHeader(
	<a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> tagValue,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> contentLen,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream
)
```

**VB**<br />
``` VB
Protected Function encodeHeader ( 
	tagValue As <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>),
	contentLen As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
protected:
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeHeader(
	<a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ tagValue, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> contentLen, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream
)
```

**F#**<br />
``` F#
member encodeHeader : 
        tagValue : <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> * 
        contentLen : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
function encodeHeader(tagValue, contentLen, stream);
```


#### Parameters
&nbsp;<dl><dt>tagValue</dt><dd>Type: <a href="T_GSF_ASN1_Coders_DecodedObject_1">GSF.ASN1.Coders.DecodedObject</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />\[Missing <param name="tagValue"/> documentation for "M:GSF.ASN1.Coders.BER.BEREncoder.encodeHeader(GSF.ASN1.Coders.DecodedObject{System.Int32},System.Int32,System.IO.Stream)"\]</dd><dt>contentLen</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="contentLen"/> documentation for "M:GSF.ASN1.Coders.BER.BEREncoder.encodeHeader(GSF.ASN1.Coders.DecodedObject{System.Int32},System.Int32,System.IO.Stream)"\]</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.BER.BEREncoder.encodeHeader(GSF.ASN1.Coders.DecodedObject{System.Int32},System.Int32,System.IO.Stream)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.BER.BEREncoder.encodeHeader(GSF.ASN1.Coders.DecodedObject{System.Int32},System.Int32,System.IO.Stream)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_BER_BEREncoder">BEREncoder Class</a><br /><a href="N_GSF_ASN1_Coders_BER">GSF.ASN1.Coders.BER Namespace</a><br />