# BERDecoder.decodeLongValue Method (Stream, DecodedObject(Int32))
 

\[Missing <summary> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.decodeLongValue(System.IO.Stream,GSF.ASN1.Coders.DecodedObject{System.Int32})"\]

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_BER">GSF.ASN1.Coders.BER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> decodeLongValue(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream,
	<a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> len
)
```

**VB**<br />
``` VB
Protected Overridable Function decodeLongValue ( 
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	len As <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
) As <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)
```

**C++**<br />
``` C++
protected:
virtual <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ decodeLongValue(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream, 
	<a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ len
)
```

**F#**<br />
``` F#
abstract decodeLongValue : 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        len : <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> -> <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> 
override decodeLongValue : 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        len : <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> -> <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> 
```

**JavaScript**<br />
``` JavaScript
function decodeLongValue(stream, len);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.decodeLongValue(System.IO.Stream,GSF.ASN1.Coders.DecodedObject{System.Int32})"\]</dd><dt>len</dt><dd>Type: <a href="T_GSF_ASN1_Coders_DecodedObject_1">GSF.ASN1.Coders.DecodedObject</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />\[Missing <param name="len"/> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.decodeLongValue(System.IO.Stream,GSF.ASN1.Coders.DecodedObject{System.Int32})"\]</dd></dl>

#### Return Value
Type: <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.decodeLongValue(System.IO.Stream,GSF.ASN1.Coders.DecodedObject{System.Int32})"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_BER_BERDecoder">BERDecoder Class</a><br /><a href="Overload_GSF_ASN1_Coders_BER_BERDecoder_decodeLongValue">decodeLongValue Overload</a><br /><a href="N_GSF_ASN1_Coders_BER">GSF.ASN1.Coders.BER Namespace</a><br />